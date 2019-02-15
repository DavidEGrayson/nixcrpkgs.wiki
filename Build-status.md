This page keeps track of which versions of nixcrpkgs work with which versions of nixpkgs and nix.

To get the version of nixcrpkgs, run `git log -1` in nixcrpkgs.  To get the version of nixpkgs, run `cat ~/.nix-defexpr/channels/nixpkgs/svn-revision`.  To get the version of nix, run `nix --version`.

To see if these versions work together, go into nixcrpkgs and run `./support/manage build`.  If it finishes without reporting errors, it means that all of the nixcrpkgs derivations we care about were successfully built.  (This won't detect run-time errors, of course.)

**On 2018-09-20, @DavidEGrayson says:** The latest versions of nixcrpkgs, nixpkgs, and nix all seem to work together.
* nixcrpkgs: 177a645db98089b3ac1afa262ccb447cd988b262
* nixpkgs: 3c95fb13ee6
* nix: 2.1.2

**On 2019-02-03, @DavidEGrayson says:** I successfully built the dev/david/2019 branch using:
* nixcrpkgs: bf9ead44d07fe5a49e054b7ea7269d6c0038aa74
* nixpkgs: 7d864c6bd63
* nix: 2.1.3

**On 2019-02-08, @DavidEGrayson says:** I successfully built the dev/david/2019 branch using:
* nixcrpkgs: 0023391a059ba7c11493367d8147ac233fbddc55
* nixpkgs: 7d864c6bd63
* nix: 2.1.3

**On 2019-02-09, @DavidEGrayson says:** I successfully built the master branch right after the 2019 update using:
* nixcrpkgs: 7a6f2c034dbd56229c71c6d5b9708c427753623d
* nixpkgs: 7d864c6bd63
* nix: 2.1.3

**On 2019-02-09, @DavidEGrayson says:** I successfully built the gcroots:
* gcroots: /nix/store/gp1qfjy27day4yaxzij3qsgf1vx0522p-gcroots.txt
* nixcrpkgs: f5bc2690909ece7d6b1d042818390465afc151c2
* nixpkgs: 7d864c6bd63
* nix: 2.1.3
