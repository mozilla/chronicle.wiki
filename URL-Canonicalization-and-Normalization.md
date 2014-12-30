### Tracking bug: https://github.com/mozilla/chronicle/issues/21

## Problem:
      
We want canonical URLs so that we can avoid displaying duplicate visits, and
see if multiple users have hit the same page, and calculate how many times or
how much time someone has spent on a single page across page loads.
     
This problem is generally known as URL normalization or canonicalization. It
occurs any time you are scraping or indexing a large number of URLs; every
search engine and sharing service must handle this.
  
## Provisional Solution 12/2014:

For now, we dodge this problem altogether.

Most of the research assumes you have crawled a website, so that you can use a
fairly large dataset to derive similarity rules. We might be able to use sampling
techniques to selectively crawl a site, and try to derive rules that way. Or, we
might try to classify different kinds of sites broadly and apply generic rulesets,
for example, news vs forum websites (content-based classification), or wordpress
vs rails websites (rules based on most common CMS routing conventions), something
like this. These are just guesses, need to look through the literature a bit more.

## Research notes:

### HTTP URL syntax

[HTTP URL syntax][url-wiki-defn] can be decomposed into:
  - scheme: also called protocol, but some URL schemes are not protocols,
    for example 'mailto'. Most commonly 'http' and 'https'.
  - colon and two slashes 
  - a host, either domain name or IP address
  - optionally a colon followed by a port number
  - the full path of the resource
  - thus, the syntax is: 
  scheme://host:port/path?query_string#fragment
  - if you include the optional and stupid username + password in the URL:
  scheme://username:password@host:port/path?query_string#fragment 
  - if you specify a protocol-relative URL:
  //host:port/path?query_string#fragment
  
Components:
  - scheme: defines HOW to connect to obtain the resource.
    - examples: http, https, ftp, file, mailto, and [many many others][schemes].
    - some schemes don't follow the HTTP URL pattern: `mailto:foo@bar.com`.
  - host: defines WHERE to connect
    - could be: domain name, literal numeric IPv4 address, or literal IPv6
      address enclosed in brackets: [db8:0c3c::99:123a].
    - DNS is case-insensitive, so the domain name, if present, is case-insensitive.
  - port: optional, given in decimal; if omitted, the scheme's default port is used
    - the http default is 80; for https, 443.
    - if specified, default schemes are redundant and should be stripped out.
  - path: defines WHAT to ask for, once connected to the server.
    - may or may not describe the filesystem path on the web server
    - the path is case-sensitive, though some servers (particularly IIS) treat it
      as case-insensitive
  - query string (optional): contains data passed to software running on the server
    - may contain key/value pairs separated by ampersands
  - fragment identifier (optional): specifies position within overall resource/document.
    - when used with HTML, usually specifies a section or location within the page
      - if used in combination with anchor els or the 'id' attribute of an el,
        will cause the browser to scroll to display that part of the page
    - of course, fragments are used by front-end templating tools to generate pages,
      so that their meaning is more like path than fragment.

### Encoding, punycode, reserved characters
  - TBD

## URL Normalization

Nice breakdown from [SO]:
  - 3 types of standard URL normalization
    - Syntax-based normalization
      - Case normalization: downcase scheme, authority (host/port) components
      - Percent-encoded normalization: decode any percent-encoded octet that
        corresponds to an unreserved character, eg %2D for hyphen, %5 for underscore
      - Path segment normalization: remove dot-segments from path component
    - Scheme-based normalization
      - Add trailing '/' after the authority component of URL
      - Remove default port number, eg 80 for the http scheme
      - Truncate the fragment portion
    - Protocol-based normalization
      - "only appropriate when results of accessing resources are equivalent"
      - eg, foo.com/bar is redirected to foo.com/bar/

Similar breakdown from [url-norm-wiki]:
  - Semantics-preserving normalizations
    - described in RFC 3986 to result in equivalent URLs
    - converting scheme and host to lower case
    - capitalizing letters in escape sequences
      - all letters within a percent-encoding triplet are case-insensitive,
        and should be capitalized
    - decoding percent-encoded octets of unreserved characters
      - percent-encoded octets in the ranges of ALPHA, DIGIT, hyphen, period,
        underscore, or tilde should be decoded to their unreserved characters.
    - removing the default port
  - Normalizations that usually preserve semantivs
    - also from RFC 3986, these normalizations MAY result in equivalent URLs
    - adding trailing '/'
      - directories are indicated with a trailing slash and should be included in URLs
      - there is no way to know if a path represents a directory or not
      - RFC 3986 suggests that if `a/b` redirects to `a/b/`, they may be considered
        to be equivalent
    - removing dot-segments
  - Normalizations that change semantics
    - these normalizations result in a semantically different URL, though it may
      still refer to the same resource
    - removing directory index: `index.html`, `default.asp`
    - removing the fragment
      - fragments aren't seen by the server, can sometimes be removed
    - replacing IP with domain name
    - limiting protocols, eg, replace 'https' with 'http'
    - removing duplicate slashes
    - removing or adding 'www' as first domain label
      - some sites redirect users from www to non-www address, or vice versa
      - normalizers can use this knowledge to normalize all URLs appropriately
    - alphabetically sorting query parameters
    - removing unused parameters (difficult to know)
    - removing default query parameters
      - sometimes a page may render identically whether a parameter is present or not
      - eg, foo.com/display?id=&sort=ascending => foo.com/display
    - removing the '?' when the query is empty

### Normalization based on URL lists: the DustBuster paper
  - All of this comes from [Schonfeld].
  - Results / claims:
    - "The most significant DUST rules can be adequately detected using a *fairly small*
       log with roughly 15,000 unique URLs"
      - we can try to apply these at some point in the future, but it'll be a while.
    - DustBuster eliminated half the duplicates in the test log.
    - TBD - look more closely at the results and inputs / training set size needed
  - The general canonicalization problem is NP-hard, so we can't expect a polynomial
    time algorithm to always produce a minimal canonicalization.
    - However, empirical data shows that this algorithm produces good savings.
    - Authors' explanations:
      - Choosing shrinking rules whenever possible typically eliminates cycles
      - Eliminating refinements of valid rules minimizes the ruleset, and leaves
        many of the rules independent of one another
  - Normalization rules for specific websites can be generated using URL lists from
    previous crawls or web server logs
    - eg, if `foo.com/story?id=xyz` appears in a log along with `foo.com/story_xyz`,
      then we can assume the two URLs are equivalent, and one can be normalized away
  - DustBuster heuristic for detecting DUST (different URLs with similar text)
    and applying it to URL lists:
    - when applied with a canonicalization algorithm, located "up to 68%" of redundant
      URLs in a list
    - focuses on similar, not identical, text, because some content, like ads, counters,
      or dates, can vary in insignificant ways across page views.
    - similarly, some URL parameters alter how pages are displayed, without
      altering their contents, eg fonts, image sizes, layout params
  - DustBuster concept: you still need "document sketches" to determine document
    similarities, but DustBuster lets you use just the URL to reduce the number of
    sketches that must be created and compared.
    - 3 heuristics: large support heuristic, small buckets heuristic, similarity likeness heuristic.
      - Large support heuristic: the support of a valid DUST rule is large.
        - Finding the support of a rule on the site requires knowing all the URLs
          associated with the site.
        - We can still determine the support of rules in the given URL list.
        - If this list is sufficiently large, we can expect the support to be
          a representative sample of the site as a whole.
        - Note that a support relation only tells us that there is a relation between
          two URLs, but does not tell us which of the two should be considered canonical.
        - The final phase of the algorithm handles this.
      - Small buckets heuristic: Much of the support of valid DUST string substitution
        is likely to belong to small buckets.
        - Idea is to filter out rules with "misleading" support
        - Again, this is a second-order filter applied to a comprehensive set of URLs
      - Similarity likeliness heuristic: The likely similar support of a valid
        DUST rule is large.
        - Uses cues from the URL list to determine which pairs in the support of a rule
          are likely to have similar content.
        - if we have previous crawl results, then we have document sketches to compare.
        - But URL lists from web server logs don't include document sketches
        - We can compare document sizes (usually given by server software)
        - Size matching is difficult because sizes change with time, especially forums
          or same page/different user, also ad size varies.
        - Rather than exact matching, for all occurrences of a unique URL, record the
          minimum and maximum observed sizes; similar URLs with sizes in this window are
          considered a likely match.
    - DUSTBUSTER: detect likely DUST rules, eliminate redundant rules, validate rules
    - Given a ruleset, the URL canonicalization algo applies the rules repeatedly
      until the output is unchanged. Rather like the RETE algorithm.
  - I don't know to what extent we (chronicle) can take advantage of this without
    ourselves getting into the web crawling business.

Similar to the DustBuster approach, many normalization techniques seem to revolve
around using web crawler output as an input dataset, using machine learning to derive
heuristics for identifying similar/same pages, then accelerating the process by either
simplifying or generalizing the ruleset. Because this is an NP-hard problem in general,
there is no best, there is only a tunable set of heuristics.
 - for example, see http://dl.acm.org/citation.cfm?id=1646283

#### Thoughts on the machine learning approach

Canonicalization along these lines, without a large training set, seems difficult at best.

So, short-term, let's use embedly to generate the canonical URL.
Where can I record decisions like this? aha, in the bug.
so, added some content to https://github.com/mozilla/chronicle/issues/21

And, with that, we're done for now.

[url-wiki-defn]: http://en.wikipedia.org/wiki/Uniform_resource_locator
[schemes]: http://en.wikipedia.org/wiki/URI_scheme#Official_IANA-registered_schemes
[SO]: http://stackoverflow.com/questions/3365271/standard-url-normalization-java
[url-norm-wiki]: http://en.wikipedia.org/wiki/URL_normalization
[Schonfeld]: http://www2007.org/papers/paper194.pdf
