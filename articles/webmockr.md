# Getting Started with webmockr

`webmockr` lets you **stub HTTP requests** so your code never has to
touch the network. You describe the request you expect, and what it
should return. When your code makes a matching request, `webmockr`
intercepts it and hands back the response you described.

You can use it inside a test suite, or in any script where you want to
avoid real requests. The examples here use
[httr2](https://httr2.r-lib.org/), but
[crul](https://docs.ropensci.org/crul/) and
[httr](https://httr.r-lib.org/) work the same way: the stubs you write
don’t change, only the code making the request does. (`crul` can also
make async requests, and `webmockr` mocks those too.)

> **Never hits the network**
>
> Every request in this vignette is stubbed, so it builds with no
> internet connection. The URLs are real-looking, but nothing is ever
> sent to them.

## The big picture

**1. Enable**

Turn `webmockr` on so it intercepts requests from your HTTP client.

**2. Stub**

Describe the request to match, and the response to give back.

**3. Request**

Run your code as normal. Matching requests get your stubbed response.

## Quick start

Install `webmockr` from CRAN, or the development version from GitHub:

``` r

install.packages("webmockr")

# development version
# install.packages("pak")
pak::pak("ropensci/webmockr")
```

Load the packages and turn mocking on:

``` r

library(httr2)
library(webmockr)

enable()
```

[`enable()`](https://docs.ropensci.org/webmockr/reference/enable.md)
turns on mocking for every supported client you have installed. Nothing
is intercepted until you call it, and
[`disable()`](https://docs.ropensci.org/webmockr/reference/enable.md)
turns it off again.

Create a stub with
[`stub_request()`](https://docs.ropensci.org/webmockr/reference/stub_request.md),
then say what to return with
[`to_return()`](https://docs.ropensci.org/webmockr/reference/to_return.md):

``` r

stub <- stub_request("get", "https://hb.cran.dev/get") %>%
  to_return(status = 200, body = "success!")

# print the stub to see how webmockr understands it
stub
#> <webmockr stub> 
#>   method: get
#>   uri: https://hb.cran.dev/get
#>   with: 
#>     query: 
#>     body: 
#>     request_headers: 
#>     auth: 
#>   to_return: 
#>   - status: 200
#>     body: success!
#>     response_headers: 
#>     should_timeout: FALSE
#>     should_raise: FALSE
```

`webmockr` re-exports the magrittr pipe (`%>%`), and the examples here
use it to build up stubs step by step.

Now make the request as you normally would:

``` r

res <- request("https://hb.cran.dev/get") %>%
  req_perform()

resp_status(res)
#> [1] 200
resp_body_string(res)
#> [1] "success!"
```

That’s it: a response with the status and body you asked for, and no
real request.

## Describing what to match

A stub always needs an HTTP method and a URI. Add
[`wi_th()`](https://docs.ropensci.org/webmockr/reference/wi_th.md) to
narrow what it matches, and the request must match **all** the
conditions you give.

### Query parameters, headers and bodies

``` r

# query parameters
stub_request("get", "https://hb.cran.dev/get") %>%
  wi_th(query = list(hello = "world")) %>%
  to_return(body = "matched the query")

# headers
stub_request("get", "https://hb.cran.dev/headers") %>%
  wi_th(headers = list("Accept" = "application/json")) %>%
  to_return(body = "matched the header")

# a request body
stub_request("post", "https://hb.cran.dev/post") %>%
  wi_th(body = list(name = "ada")) %>%
  to_return(status = 201, body = '{"id": 1}')
```

``` r

request("https://hb.cran.dev/get") %>%
  req_url_query(hello = "world") %>%
  req_perform() %>%
  resp_body_string()
#> [1] "matched the query"

request("https://hb.cran.dev/headers") %>%
  req_headers(Accept = "application/json") %>%
  req_perform() %>%
  resp_body_string()
#> [1] "matched the header"

request("https://hb.cran.dev/post") %>%
  req_body_json(list(name = "ada")) %>%
  req_perform() %>%
  resp_status()
#> [1] 201
```

Query parameters and header names are normalized, so `hello world` and
`hello%20world` match, and so do `Content-Length` and `content_length`.
See [How webmockr
works](https://docs.ropensci.org/webmockr/articles/how-webmockr-works-basics.html)
for the details.

### Regular expressions

Use `uri_regex` when the exact URI isn’t known up front, e.g., when it
has an ID in it:

``` r

stub_request("get", uri_regex = "hb\\.cran\\.dev/users/[0-9]+") %>%
  to_return(body = "some user")
```

``` r

request("https://hb.cran.dev/users/42") %>%
  req_perform() %>%
  resp_body_string()
#> [1] "some user"
```

### Partial matching

When a request has many parameters but you only care about one or two,
wrap the bits you care about in
[`including()`](https://docs.ropensci.org/webmockr/reference/including.md).
Use
[`excluding()`](https://docs.ropensci.org/webmockr/reference/including.md)
to require that something is absent.

``` r

stub_request("get", "https://hb.cran.dev/search") %>%
  wi_th(query = including(list(q = "r"))) %>%
  to_return(body = "found it")
```

``` r

# `page` isn't in the stub, but the request still matches
request("https://hb.cran.dev/search") %>%
  req_url_query(q = "r", page = 2) %>%
  req_perform() %>%
  resp_body_string()
#> [1] "found it"
```

## Describing the response

[`to_return()`](https://docs.ropensci.org/webmockr/reference/to_return.md)
sets the `status`, `body` and `headers` of the response.

``` r

stub_request("get", "https://hb.cran.dev/teapot") %>%
  to_return(
    status = 418,
    body = "I'm a teapot!",
    headers = list(im_a = "teapot")
  )
```

> **`httr2` turns HTTP errors into R errors**
>
> `httr2` raises an R error for 4xx and 5xx responses, and `webmockr`
> keeps that behavior. So a stub with `status = 418` gives you an error
> from
> [`req_perform()`](https://httr2.r-lib.org/reference/req_perform.html),
> just like the real thing. To get the response back instead, use
> [`req_error()`](https://httr2.r-lib.org/reference/req_error.html).

``` r

res <- request("https://hb.cran.dev/teapot") %>%
  req_error(is_error = \(resp) FALSE) %>%
  req_perform()

resp_status(res)
#> [1] 418
resp_header(res, "im_a")
#> [1] "teapot"
```

### A sequence of responses

Chain several
[`to_return()`](https://docs.ropensci.org/webmockr/reference/to_return.md)
calls to get a different response each time the stub is matched. Use
`times` to repeat one. This is handy for testing retries, or a run of
redirects followed by a success.

``` r

stub_request("get", "https://hb.cran.dev/flaky") %>%
  to_return(status = 503, times = 2) %>%
  to_return(status = 200, body = "ok")
```

``` r

get_status <- function() {
  request("https://hb.cran.dev/flaky") %>%
    req_error(is_error = \(resp) FALSE) %>%
    req_perform() %>%
    resp_status()
}

# fails twice, then succeeds
vapply(1:3, function(i) get_status(), integer(1))
#> [1] 503 503 200
```

Once a stub runs out of responses, it keeps returning the last one. The
exception is
[`to_timeout()`](https://docs.ropensci.org/webmockr/reference/to_timeout.md)
and
[`to_raise()`](https://docs.ropensci.org/webmockr/reference/to_raise.md)
(below): requests that fail don’t repeat.

### Timeouts and errors

[`to_timeout()`](https://docs.ropensci.org/webmockr/reference/to_timeout.md)
simulates a request timing out, and
[`to_raise()`](https://docs.ropensci.org/webmockr/reference/to_raise.md)
raises an exception of your choosing.
[`to_raise()`](https://docs.ropensci.org/webmockr/reference/to_raise.md)
takes [fauxpas](https://sckott.github.io/fauxpas/) HTTP error classes
(or any R6 error class generator).

``` r

stub_request("get", "https://hb.cran.dev/slow") %>% to_timeout()
```

``` r

tryCatch(
  request("https://hb.cran.dev/slow") %>% req_perform(),
  error = function(e) cat(conditionMessage(e))
)
#> Request Timeout (HTTP 408).
#>  - The client did not produce a request within the time that the server was prepared to wait. The client MAY repeat the request without modifications at any later time.
```

``` r

stub_request("get", "https://hb.cran.dev/bad") %>%
  to_raise(fauxpas::HTTPBadRequest)
```

``` r

tryCatch(
  request("https://hb.cran.dev/bad") %>% req_perform(),
  error = function(e) cat(conditionMessage(e))
)
#> Bad Request (HTTP 400).
#>  - The request could not be understood by the server due to malformed syntax. The client SHOULD NOT repeat the request without modifications.
```

## When no stub matches

By default, `webmockr` doesn’t allow real requests while enabled. If a
request doesn’t match any stub, you get an error that includes a snippet
you can copy to stub it:

``` r

webmockr_reset()

tryCatch(
  request("https://hb.cran.dev/oops") %>%
    req_headers(Accept = "application/json") %>%
    req_perform(),
  error = function(e) cat(conditionMessage(e))
)
#> Real HTTP connections are disabled.
#> ! Unregistered request:
#> ℹ GET:  https://hb.cran.dev/oops   with headers {Accept: application/json}
#> 
#> You can stub this request with the following snippet:
#>  stub_request('get', uri = 'https://hb.cran.dev/oops') %>%
#>      wi_th(
#>        headers = list('Accept' = 'application/json')
#>      )
#> 
#> 
#> 
#> ============================================================
```

If you’d like unmatched requests to go through to the real server
instead, run
[`webmockr_allow_net_connect()`](https://docs.ropensci.org/webmockr/reference/webmockr_configure.md).
Run
[`webmockr_disable_net_connect()`](https://docs.ropensci.org/webmockr/reference/webmockr_configure.md)
to switch back. Stubbed requests always get the stubbed response, even
when real requests are allowed. See
[`?webmockr_configure`](https://docs.ropensci.org/webmockr/reference/webmockr_configure.md)
for finer control, e.g., allowing only localhost.

## Writing to disk

When code writes a response to a file, your stub needs to do the same.
[`mock_file()`](https://docs.ropensci.org/webmockr/reference/mock_file.md)
tells `webmockr` the path to write to, and what to write:

``` r

webmockr_reset()

path <- tempfile(fileext = ".json")

stub <- stub_request("get", "https://hb.cran.dev/file") %>%
  to_return(body = mock_file(path, '{"hello": "mars"}'))

invisible(request("https://hb.cran.dev/file") %>% req_perform(path = path))

readLines(path, warn = FALSE)
#> [1] "{\"hello\": \"mars\"}"
```

You can also point `body` at an existing file, e.g.,
`to_return(body = file("path/to/file.json"))`. Writing to disk is
supported for `httr2`, `crul` and `httr`. See
[`?mock_file`](https://docs.ropensci.org/webmockr/reference/mock_file.md)
and
[`?"mocking-disk-writing"`](https://docs.ropensci.org/webmockr/reference/mocking-disk-writing.md)
for more.

## Looking at what happened

`webmockr` keeps track of the stubs you made and the requests that came
in, which you can look at when you want to know why a request did or
didn’t match.

``` r

webmockr_reset()

stub <- stub_request("get", "https://hb.cran.dev/get") %>%
  to_return(body = "hi")
other <- stub_request("post", "https://hb.cran.dev/post")

# make the same request twice
for (i in 1:2) {
  request("https://hb.cran.dev/get") %>% req_perform()
}
```

``` r

# all the stubs
stub_registry()
#> <webmockr stub registry> 
#>  Registered Stubs
#>   GET: https://hb.cran.dev/get    | to_return:   with body "hi"
#>   POST: https://hb.cran.dev/post

# how many requests matched a stub
request_count(stub, quiet = TRUE)
#> [1] 2
request_counts(quiet = TRUE)$count
#> [1] 2 0

# every request that was made
request_registry()
#> <webmockr request registry> 
#>  Registered Requests
#>   GET:  https://hb.cran.dev/get was made 2 times

# the most recent request
webmockr::last_request()
#> <RequestSignature> 
#>   method: GET
#>   uri: https://hb.cran.dev/get
#>   headers: 
#>      <unnamed>:
```

[`request_registry_filter()`](https://docs.ropensci.org/webmockr/reference/request_registry_filter.md)
filters the requests by method, URL, body or headers, and
[`last_stub()`](https://docs.ropensci.org/webmockr/reference/last_stub.md)
gives you the most recent stub. (`httr2` also has a
[`last_request()`](https://docs.ropensci.org/webmockr/reference/last_request.md),
so it’s safest to write
[`webmockr::last_request()`](https://docs.ropensci.org/webmockr/reference/last_request.md)
when you’ve loaded both.)

When you want a clean slate,
[`stub_registry_clear()`](https://docs.ropensci.org/webmockr/reference/stub_registry_clear.md)
and
[`request_registry_clear()`](https://docs.ropensci.org/webmockr/reference/request_registry.md)
empty each registry, and
[`webmockr_reset()`](https://docs.ropensci.org/webmockr/reference/webmockr_reset.md)
does both.

## Inside a test framework

`webmockr` is made for tests. A test creates its stubs, runs the code
under test, and checks the result. Here is a test using `testthat`:

``` r

library(testthat)

test_that("the API client returns the user's name", {
  withr::defer(webmockr_reset())

  stub <- stub_request("get", "https://hb.cran.dev/users/1") %>%
    to_return(
      body = '{"name": "ada"}',
      headers = list("Content-Type" = "application/json")
    )

  res <- request("https://hb.cran.dev/users/1") %>% req_perform()

  expect_s3_class(res, "httr2_response")
  expect_equal(resp_status(res), 200)
  expect_equal(resp_body_json(res)$name, "ada")
})
#> Test passed with 3 successes 🌈.
```

Some tips for a whole test suite:

- Call
  [`enable()`](https://docs.ropensci.org/webmockr/reference/enable.md)
  once, in `tests/testthat/setup.R` (or a helper file), and undo it with
  `withr::defer(disable(), teardown_env())`.
- Call
  [`webmockr_reset()`](https://docs.ropensci.org/webmockr/reference/webmockr_reset.md)
  at the end of each test, as above, so stubs and request counts don’t
  leak from one test to the next.
- Use
  [`request_count()`](https://docs.ropensci.org/webmockr/reference/request_count.md)
  to assert that a request was made (or wasn’t) the number of times you
  expect.

## Where to next

- The reference docs, starting with
  [`?stub_request`](https://docs.ropensci.org/webmockr/reference/stub_request.md),
  cover every option.
- [How webmockr
  works](https://docs.ropensci.org/webmockr/articles/how-webmockr-works-basics.html)
  explains the ideas behind matching, and [the
  details](https://docs.ropensci.org/webmockr/articles/how-webmockr-works-details.html)
  maps the code for contributors.
- The [HTTP testing book](https://books.ropensci.org/http-testing/)
  covers `webmockr` alongside [vcr](https://docs.ropensci.org/vcr/),
  which records real responses and replays them in later runs.
- Found a bug, or have an idea? [Open an
  issue](https://github.com/ropensci/webmockr/issues).
