# Rinda

A module to implement the Linda distributed computing paradigm in Ruby.

Rinda is part of DRb (dRuby).

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'rinda'
```

And then execute:

    $ bundle install

Or install it yourself as:

    $ gem install rinda

## Security

Rinda is built on dRuby. As dRuby allows remote clients to invoke
arbitrary methods, you must use Rinda only on a trusted network where
all hosts and users that can connect to it are trusted. Don't expose
Rinda to an untrusted network such as the Internet.

`Rinda::RingServer` and `Rinda::RingFinger` use UDP broadcast and
multicast to find tuple spaces. `Rinda::RingServer` deserializes any
received UDP packet with `Marshal.load` and writes the result to its
tuple space. `Rinda::RingFinger` uses any tuple space that replies to
it. So they are also safe only on a trusted network.

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake test` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `lib/rinda/rinda.rb`, and then run `bundle exec rake release`, which will create a git tag for the version and push git commits and tags. GitHub Actions will create a GitHub Release and push the `.gem` file to [rubygems.org](https://rubygems.org) with Trusted Publishing.

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/ruby/rinda.

