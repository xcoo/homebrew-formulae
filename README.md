# Xcoo / Homebrew Formulae

Xcoo's formulae for the [Homebrew][homebrew] package manager.

## Usage

`brew install xcoo/formulae/<formula>`

or `brew tap xcoo/formulae` and then `brew install <formula>`.

## Supported Formulae

- [`cljam`](cljam.rb)
- [`gnife`](gnife.rb)
- [`kyoto-cabinet-java`](kyoto-cabinet-java.rb)
- [`libbwa`](libbwa.rb)
- [`papery`](papery.rb)

[homebrew]: http://brew.sh/

## Local Development of Homebrew Formulae

``` bash
$ brew tap-new local/debug
Initialized empty Git repository in /opt/homebrew/Library/Taps/local/homebrew-debug/.git/
$ brew trust local/debug
Trusted tap: local/debug
$ cp <Formulae>.rb "$(brew --repository local/debug)/Formula/"
$ brew install local/debug/<Formulae>
```
