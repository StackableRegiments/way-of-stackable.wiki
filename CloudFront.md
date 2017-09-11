- Distributions
- Create Distribution
- Select Web
- Select instance (must be elastic IP)
- Add 'www' as CNAME

When it's up and running, test with cache domain name.

When that works, point DNS CNAME record at cache, not origin.