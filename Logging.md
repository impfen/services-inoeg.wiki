As a technical product we need to do _some_ logging to ensure we can properly identify and fix errors.

Note: This entire page is draft and not final and needs to be discussed first.

# What are we logging where?

## Backend: NGINX error log

### What are we logging?
- ...
- ...
- ...

## Backend: NGINX access log

### What are we logging?
- ...
- ...
- ...

## Backend: Redis log

### What are we logging?
- ...
- ...
- ...

Note: Redis is not accessible or in use by any public IP, i.e. it is only accessed by the backend itself. All data that is written to Redis is also already encrypted. We therefore do not log any privacy-relevant data.

## Frontend: Browser

### What are we logging?
- ...
- ...
- ...

# What is our log retention?

## Backend: NGINX error log
- x days -> data is deleted after x days

## Backend: NGINX access log
- x days -> data is deleted after x days

## Backend: Redis log
- x days -> data is deleted after x days

## Frontend: Browser
- no retention (no cookies, no local storage, etc.)

# Where are logs stored?

## on infra.run infrastructure
- infra.run retains logs for 3 days
- logs older than 3 days are anonymized (summarized, grouped) and retained

## on our external log server / Elastic Search
- x days -> data is deleted after x days
