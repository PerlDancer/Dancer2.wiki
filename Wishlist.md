Want to help the Dancer community, but not sure where to start? Here's a curated list of things the Dancer Core Developers or members of the community have expressed interest in seeing in Dancer2. Some of these exist in the `Dancer::Plugin` ecosystem already:
* CORS (see [Dancer::Plugin::CORS](https://metacpan.org/pod/Dancer::Plugin::CORS))
* Nonce - https://stackoverflow.com/questions/4145531/how-to-create-and-use-nonces
* Template::AutoFilter ([see this Github issue](https://github.com/PerlDancer/Dancer2/issues/1545))
* Queue backends: files, memcached, CHI, Kafka, and DBIx::Class
* Sitemap (see [Dancer::Plugin::SiteMap](https://metacpan.org/pod/Dancer::Plugin::SiteMap))
* CDN (see [Dancer::Plugin::CDN](https://metacpan.org/pod/Dancer::Plugin::CDN))
* WebDAV (see [Dancer::Plugin::WebDAV](https://metacpan.org/pod/Dancer::Plugin::WebDAV))
* Statsd (see [Dancer-Plugin-StatsD-0.0001](https://metacpan.org/dist/Dancer-Plugin-StatsD))

SaaS/3rd Party Integrations (via plugins):
* Logz.io
* SendGrid
* Mailgun
* Slack/Teams integration
* Sentry
* Honeycomb
* Splunk
* Papertrail
* Twilio/SMS
* Gravatar
* Disqus

Better OpenAPI integration would be amazing.

If you're not sure where to start, [Dancer2::Plugin::Adapter](https://metacpan.org/pod/Dancer2::Plugin::Adapter) from Yanick is a great pattern to use for many of these.