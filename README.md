# Restify

[![Gem Version](https://img.shields.io/gem/v/restify?logo=ruby)](https://rubygems.org/gems/restify)
[![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/jgraichen/restify/test.yml?logo=github)](https://github.com/jgraichen/restify/actions)

Restify is an hypermedia REST client that does parallel, concurrent and keep-alive requests by default.

Restify scans Link headers and returned resource for links and relations to other resources, represented as RFC6570 URI Templates, and exposes those to the developer.

Restify can be used to consume hypermedia REST APIs (like GitHubs), to build a site-specific library or to use within your own backend services.

Restify is build upon the following libraries:

* [addressable](https://github.com/sporkmonger/addressable)
* [ethon](https://github.com/typhoeus/ethon), using libcurl

Restify uses libcurl via Ethon by default. The older [Typhoeus](https://github.com/typhoeus/typhoeus) adapter is deprecated and will be removed in Restify 4.0. Please [open an issue](https://github.com/jgraichen/restify/issues) if the Ethon adapter does not work for you. Until then, add `typhoeus` to your Gemfile and configure the adapter to keep using it:

```ruby
Restify.adapter = Restify::Adapter::Typhoeus.new
```

The default Ethon adapter should work with forking, e.g. in Puma or Unicorn workers. Requests still pending when forking are aborted in the child process. If libcurl was already used before forking, Ethon only allows new requests in the child process after calling `Ethon::Curl.allow_handles_after_fork!`, e.g. in Puma's `before_worker_boot` hook (not supported on macOS).

Restify includes processors to parse responses and to extract links between resources. The following formats are can be parsed:

* JSON
* MessagePack

Links are extracted from

* HTTP Link header
* Github-style relations in payloads

## Installation

Add it to your Gemfile:

```ruby
gem 'restify', '~> 3.0'
```

Or install it manually:

```console
gem install restify
```

## Usage

Create new Restify object. It essentially means to request some start-resource usually the "root" resource:

```ruby
client = Restify.new('https://api.github.com').get.value
# => {"current_user_url"=>"https://api.github.com/user",
#     "current_user_authorizations_html_url"=>"https://github.com/settings/connections/applications{/client_id}",
# ...
#     "repository_url"=>"https://api.github.com/repos/{owner}/{repo}",
# ...
```

We are essentially requesting `'http://api.github.com'` via HTTP `get`. `get` is returning a `Promise`, similar to Java's `Future`. The `value` call resolves the returned `Promise` by blocking the thread until the resource is actually there. `value!` will additionally raise errors instead of returning `nil`. You can chain handlers using the `then` method. This allows you to be build a dependency chain that will be executed when the last promise is needed.

As we can see GitHub returns us a field `repository_url` with a URI template. Restify automatically scans for `*_url` fields in the JSON response and exposes these as relations. It additionally scans the HTTP Header field `Link` for relations like pagination.

We can now use the relations to navigate from resource to resource like a browser from one web page to another page.

```ruby
repositories = client.rel(:repository)
# => #<Restify::Relation:0x00000005548968 @context=#<Restify::Context:0x007f6024066ae0 @uri=#<Addressable::URI:0x29d8684 URI:https://api.github.com>>, @template=#<Addressable::Template:0x2aa44a0 PATTERN:https://api.github.com/repos/{owner}/{repo}>>
```

This gets us the relation named `repository` that we can request now. The usual HTTP methods are available on a relation:

```ruby
def get(params, params:, headers:, **)
def head(params, params:, headers:, **)
def delete(params, params:, headers:, **)

def put(data = nil, params:, headers:, **)
def post(data = nil, params:, headers:, **)
def patch(data = nil, params:, headers:, **)
```

URL templates can define some parameters such as `{owner}` or `{repo}`. They will be expanded from the `params` given to the HTTP method.

Now send a GET request with some parameters to request a specific repository:

```ruby
repo = repositories.get({owner: 'jgraichen', repo: 'restify'}).value
```

Now fetch a list of commits for this repo and get this first one:

```ruby
commit = repo.rel(:commits).get.value.first
```

And print it:

```ruby
puts "Last commit: #{commit['sha']}"
puts "By #{commit['commit']['author']['name']} <#{commit['commit']['author']['email']}>"
puts "#{commit['commit']['message']}"
```

See commented example in main spec [`spec/restify_spec.rb`](https://github.com/jgraichen/restify/blob/master/spec/restify_spec.rb#L100) or in the `examples` directory.

## Testing with WebMock

Restify can intercept requests for [WebMock](https://github.com/bblimke/webmock), independent of the adapter in use. Load it after WebMock, before WebMock is enabled, e.g. in your `spec_helper.rb`:

```ruby
require 'webmock/rspec'
require 'restify/webmock'
```

Note: Stubbed responses are returned as they are, including redirects, like WebMock does for other libcurl-based libraries. Requests not stubbed are passed on to the adapter if WebMock allows connections.

For tests relying on actual HTTP behavior, e.g. following redirects, run a local stub server instead, so that requests are sent over the network by the adapter.

WebMock's own Typhoeus integration is not needed for Restify and can be disabled. Otherwise, requests are reported a second time, when they are passed on to the Typhoeus adapter:

```ruby
WebMock.enable!(except: %i[typhoeus])
```

Keep it enabled if your application uses Typhoeus directly, too.

## Upgrading from 2.x

Restify 3.0 requires Ruby 3.3 or newer. See the [CHANGELOG](CHANGELOG.md) for all changes. Most applications only need to check the following:

* **Adapter:** Requests use the new Ethon adapter by default, and `typhoeus` is not installed with Restify anymore. Add `typhoeus` to your Gemfile if your application uses it directly.
* **WebMock:** Add `require 'restify/webmock'` to your test setup, see [Testing with WebMock](#testing-with-webmock). WebMock's Typhoeus integration does not intercept requests from the default adapter.
* **Forking:** If libcurl is already used before forking, e.g. with preloaded applications, call `Ethon::Curl.allow_handles_after_fork!` in the child process.
* **Invalid response bodies:** `#value!` does not raise a parser error, such as `JSON::ParserError`, anymore. A `Restify::ParseError` is raised when accessing the data of the resource instead.
* **Logging:** The `logging` gem is not used anymore, and nothing is logged by default. Set a logger with `Restify.logger = Logger.new($stdout)`.
* **Dependencies:** `activesupport`, `concurrent-ruby`, `hitimes`, `logging`, and `typhoeus` are not installed with Restify anymore. Add them to your Gemfile if your application relies on them.

## Contributing

1. [Fork it](http://github.com/jgraichen/restify/fork)
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit specs for your feature so that I do not break it later
4. Commit your changes (`git commit -am 'Add some feature'`)
5. Push to the branch (`git push origin my-new-feature`)
6. Create new Pull Request

## License

Copyright (C) 2014-2026 Jan Graichen

This program is free software: you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU Lesser General Public License along with this program.  If not, see <http://www.gnu.org/licenses/>.
