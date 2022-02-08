As a technical product we need to do _some_ logging to ensure we can properly identify and fix errors.

Note: This entire page is draft and not final and needs to be discussed first.

We log in the following places:

# Backend

##NGINX error log

### What are we logging?
- ...
- ...
- ...

## NGINX access log

### What are we logging?
- ...
- ...
- ...

## Redis log

### What are we logging?
- ...
- ...
- ...

Note: Redis is not accessible or in use by any public IP, i.e. it is only accessed by the backend itself. All data that is written to Redis is also already encrypted. We therefore do not log any privacy-relevant data.

# Frontend
