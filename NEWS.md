# News

## 0.2.1 - 2026-12-23

### Improvements

  * Changed to require Ruby 2.7 or later. `require "rinda/tuplespace"`
    failed on Ruby 2.6 or earlier because drb 2.0.x that older Rubies
    resolve to calls `ruby2_keywords` without requiring it.
    * GH-14
    * Patch by Hiroshi SHIBATA

  * Added `COPYING` and `BSDL` license files same as ruby/ruby.
    * Patch by Hiroshi SHIBATA

  * Added a security section to README. Rinda must be used only on a
    trusted network.
    * GH-15
    * GH-18
    * Reported by Jun Aruga

  * `Rinda::TupleSpace`: Changed to never expire tuples and
    `read`/`take`/`notify` without expiry. They expired at 2038-01-19.
    * GH-16

### Thanks

  * Hiroshi SHIBATA

  * Jun Aruga
