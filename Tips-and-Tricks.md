## Only Show In-scope Items
By default, BBOT outputs data up to 1 hop away from the main target. If you only want to see in-scope items, you can either grep the output for the `in-scope` tag, or you can change `scope_report_distance` to `0` in the config.
~~~bash
# -c scope_report_distance=0 overrides that same value in ~/.config/bbot.yml
bbot -f subdomain-enum -t evilcorp.com -c scope_report_distance=0
~~~

## Speed Up Scans By Disabling DNS Resolution
In cases where you already have a list of discovered targets (e.g. URLs), you may want to speed up the scan by skipping BBOT's DNS resolution. You can do this by setting `dns_resolution` to `false`.
~~~bash
bbot -m httpx gowitness wappalyzer -t urls.txt -c dns_resolution=false
~~~