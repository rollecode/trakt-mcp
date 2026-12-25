### 1.1.2: 2026-12-25

* Show where access goes on login page
* Block other sites from framing login page
* Hide server paths from error replies

### 1.1.1: 2026-12-08

* Fix leaked connections hanging the server

### 1.1.0: 2026-10-02

* Page results larger than 20 000 tokens
* Add get_result_page to page, filter and narrow them
* Parse JSON bodies containing invalid UTF-8

### 1.0.3: 2026-09-28

* Keep idle sessions for 24 hours

### 1.0.2: 2026-09-21

* Reach every watched and collected show, not just 100

### 1.0.1: 2026-09-19

* Report its own name, not Cronometer's

### 1.0.0: 2026-09-15

* Every Trakt API endpoint as a tool
* Spec built by Trakt's own OpenAPI generator
* Device-code sign-in with automatic token refresh
* Pagination headers reported beside each result
* Coverage test compares tools against the spec