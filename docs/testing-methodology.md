# WAF Testing Methodology

## 1. Objective

Evaluate whether the deployed WAF detects and blocks selected
malicious HTTP request patterns while allowing tested legitimate
application traffic.

## 2. Scope

Target systems:

- Ubuntu WAF defender: 10.77.0.20
- Juice Shop: juice.waf-lab.test
- DVWA: dvwa.waf-lab.test

Testing originated from the Kali attacker VM at 10.77.0.10.

Only the isolated lab applications and network were in scope.

## 3. Testing phases

### Phase 1: Connectivity and baseline

- Verify attacker-to-defender connectivity.
- Resolve protected hostnames.
- Request application landing pages.
- Record normal HTTP response codes.

### Phase 2: Detection-only evaluation

ModSecurity was temporarily configured in DetectionOnly mode.

Representative SQL injection, XSS and path-traversal patterns
were submitted.

Audit events were examined to identify CRS matches.

### Phase 3: Blocking evaluation

ModSecurity was changed to blocking mode.

The same representative attack categories were submitted.

HTTP responses and audit events were correlated.

### Phase 4: Legitimate input testing

The following input categories were tested:

- Ordinary search text.
- Numeric parameters.
- Text containing punctuation.
- Email-like values.
- Date-like values.

These requests were tested against both applications.

### Phase 5: HTTP method testing

The following methods were tested:

GET, HEAD, POST, OPTIONS, TRACE, PUT, DELETE, PATCH and CONNECT.

No destructive request bodies were supplied.

### Phase 6: Request-body testing

Tests covered:

- JSON request bodies.
- Form request bodies.
- Multipart requests.
- Oversized request bodies.

Temporary audit settings were used to inspect request bodies.
The final configuration was restored to RelevantOnly with
audit parts ABIJDEFHZ.

### Phase 7: Application validation

Juice Shop API search functionality was tested.

DVWA login and authenticated page access were tested with
a valid session and CSRF token.

### Phase 8: Hardening validation

Checks covered:

- UFW policy.
- Backend port accessibility.
- Security response headers.
- NGINX version disclosure.
- ModSecurity audit configuration.

## 4. Evidence sources

Evidence was collected from:

- curl HTTP responses.
- NGINX access logs.
- NGINX error logs.
- ModSecurity audit logs.
- NGINX configuration validation.
- UFW status output.
- Application responses.

## 5. Interpretation

An HTTP status code alone does not always identify which
component rejected a request.

WAF blocking conclusions should be supported by corresponding
ModSecurity audit events where available.

The RelevantOnly audit policy does not record every normal
request. Absence of an audit event is not proof that no rule
matched.

## 6. Limitations

- The tests cover selected payloads, not all possible attacks.
- Successful HTTP responses do not prove every application
feature works correctly.
- Some method responses may originate from NGINX, ModSecurity
or the upstream application.
- The recorded firewall rules include a NAT-side TCP port 80 exception
  that was outside this assessment's isolated-interface test scope;
  the NAT virtual-host configuration was not available for verification.
- Request-body tests against the application root do not prove
that an application endpoint processed the submitted body.
- The results do not constitute a formal penetration test
or production security certification.
