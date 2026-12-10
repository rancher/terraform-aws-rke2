# Changelog

## [3.0.4](https://github.com/rancher/terraform-aws-rke2/compare/v3.0.3...v3.0.4) (2026-12-09)


### Bug Fixes

* bump aws-actions/configure-aws-credentials from 6.3.0 to 6.3.2 ([#306](https://github.com/rancher/terraform-aws-rke2/issues/306)) ([3eed882](https://github.com/rancher/terraform-aws-rke2/commit/3eed882a6f0be6e50fe7a27e42b1efbcad7f1c4f))
* bump rancher-eio/read-vault-secrets from dfae8acd43a9e170fca5f90168da22f814fe4e9a to 4c8f4e741954651c502bb7739c46ae1bad26b44d ([#302](https://github.com/rancher/terraform-aws-rke2/issues/302)) ([0b42864](https://github.com/rancher/terraform-aws-rke2/commit/0b42864e601bb2288233cdc8da221119aa907a7a))

## [3.0.3](https://github.com/rancher/terraform-aws-rke2/compare/v3.0.2...v3.0.3) (2026-09-20)


### Bug Fixes

* falling back to node 24 since node 26 is failing to build ([#300](https://github.com/rancher/terraform-aws-rke2/issues/300)) ([a921192](https://github.com/rancher/terraform-aws-rke2/commit/a92119281e4b7f0aa40edb1cb127f557bfa80065))
* update install module ([#298](https://github.com/rancher/terraform-aws-rke2/issues/298)) ([d4a56b8](https://github.com/rancher/terraform-aws-rke2/commit/d4a56b8bcd22d6a26cdf5f99888f131248c64639))

## [3.0.2](https://github.com/rancher/terraform-aws-rke2/compare/v3.0.1...v3.0.2) (2026-09-16)


### Bug Fixes

* bump aws-actions/configure-aws-credentials from 6.2.3 to 6.2.4 ([#295](https://github.com/rancher/terraform-aws-rke2/issues/295)) ([9381e34](https://github.com/rancher/terraform-aws-rke2/commit/9381e344ef0d243aad92f5b19ca515bce55240d8))
* bump rancher-eio/read-vault-secrets from 7282bf97898cd1c16c89f837e0bb442e6d384c89 to dfae8acd43a9e170fca5f90168da22f814fe4e9a ([#294](https://github.com/rancher/terraform-aws-rke2/issues/294)) ([069f837](https://github.com/rancher/terraform-aws-rke2/commit/069f837eb9975cb8f0d04c9296e36efd41cf51ca))
* update modules ([#296](https://github.com/rancher/terraform-aws-rke2/issues/296)) ([af871e4](https://github.com/rancher/terraform-aws-rke2/commit/af871e4db7cb422a401cd8ada28b02474915ff1a))

## [3.0.1](https://github.com/rancher/terraform-aws-rke2/compare/v3.0.0...v3.0.1) (2026-08-20)


### Bug Fixes

* add agentic framework ([#242](https://github.com/rancher/terraform-aws-rke2/issues/242)) ([57c8483](https://github.com/rancher/terraform-aws-rke2/commit/57c84838ef5363853393662ccc9655c95f783636))
* add better information on how to make and execute plans ([#246](https://github.com/rancher/terraform-aws-rke2/issues/246)) ([4d4de42](https://github.com/rancher/terraform-aws-rke2/commit/4d4de4220d5eb4545be6576491511190b68b3b0f))
* add no-color option and fix test summary output ([#270](https://github.com/rancher/terraform-aws-rke2/issues/270)) ([3c8e7c7](https://github.com/rancher/terraform-aws-rke2/commit/3c8e7c7bbe41668acf91f218ec856bfbf7ef2152))
* add review proxy workflow and resolve parallel test failures ([#283](https://github.com/rancher/terraform-aws-rke2/issues/283)) ([940496b](https://github.com/rancher/terraform-aws-rke2/commit/940496b274cb485b12dbe9a3690ab2e0eff1bb3d))
* add scripts for pull requests and syncs ([#269](https://github.com/rancher/terraform-aws-rke2/issues/269)) ([08b3ed2](https://github.com/rancher/terraform-aws-rke2/commit/08b3ed251ccfe3edd26e3a9e828593cd19109da2))
* add troubleshooting information and consolidate workflow scripts ([#261](https://github.com/rancher/terraform-aws-rke2/issues/261)) ([d117acf](https://github.com/rancher/terraform-aws-rke2/commit/d117acf40ae89818f97790126d84e8d7db9ea746))
* bump actions/setup-go from 6.5.0 to 7.0.0 ([#257](https://github.com/rancher/terraform-aws-rke2/issues/257)) ([a5a1c22](https://github.com/rancher/terraform-aws-rke2/commit/a5a1c2260da297a3cf3c457d356bf26df24d829e))
* bump aws-actions/configure-aws-credentials from 6.2.0 to 6.2.2 ([#258](https://github.com/rancher/terraform-aws-rke2/issues/258)) ([a838e4c](https://github.com/rancher/terraform-aws-rke2/commit/a838e4c3264b2d356925ac135b20290dc09446e6))
* bump fossas/fossa-action from 1.9.0 to 2.0.0 ([#256](https://github.com/rancher/terraform-aws-rke2/issues/256)) ([0f45aa9](https://github.com/rancher/terraform-aws-rke2/commit/0f45aa92cad3bfcfd5d59d9c04c74cbdde4e2953))
* bump rancher/server/aws from 2.0.3 to 2.0.4 in /test/test_relay ([#279](https://github.com/rancher/terraform-aws-rke2/issues/279)) ([8556f64](https://github.com/rancher/terraform-aws-rke2/commit/8556f644ca8827af59c25bd1efda56f02651243c))
* define commit guidelines and agent rules ([#266](https://github.com/rancher/terraform-aws-rke2/issues/266)) ([7eb9205](https://github.com/rancher/terraform-aws-rke2/commit/7eb920556c1dfe1b5361fd5cbbb05fe97fa2b5ff))
* deploy settings and git security block hook ([#268](https://github.com/rancher/terraform-aws-rke2/issues/268)) ([fa860c0](https://github.com/rancher/terraform-aws-rke2/commit/fa860c0d689b5d1afe76857e2f7f30c61381ce20))
* drop multi-linux server and make ipv6 dig fallback safe ([#290](https://github.com/rancher/terraform-aws-rke2/issues/290)) ([f385577](https://github.com/rancher/terraform-aws-rke2/commit/f385577a4f662f6097c751f2b772334371469a81))
* expand nix env and add utility tools ([#265](https://github.com/rancher/terraform-aws-rke2/issues/265)) ([a5c79ee](https://github.com/rancher/terraform-aws-rke2/commit/a5c79ee6eab7b48468797a464f845b01fa5482c2))
* fix go dependency CI, use proper commit message ([#244](https://github.com/rancher/terraform-aws-rke2/issues/244)) ([d38694f](https://github.com/rancher/terraform-aws-rke2/commit/d38694f8d127e41706670e46ab6b306a375a24e7))
* fix release ci by removing mount point files ([#248](https://github.com/rancher/terraform-aws-rke2/issues/248)) ([33f3b90](https://github.com/rancher/terraform-aws-rke2/commit/33f3b90624a71718333de1a51138ab39dc3707f2))
* implement commit management and workflows ([#267](https://github.com/rancher/terraform-aws-rke2/issues/267)) ([5f716f4](https://github.com/rancher/terraform-aws-rke2/commit/5f716f4d5765ef585321e70fd9bb8eb45533f84e))
* overhaul testing harness to prevent CPU pinning ([#264](https://github.com/rancher/terraform-aws-rke2/issues/264)) ([3058cfd](https://github.com/rancher/terraform-aws-rke2/commit/3058cfd545e0f82118ff13c6fe3e79204e168896))
* Refactor workflows ([#239](https://github.com/rancher/terraform-aws-rke2/issues/239)) ([c39b97b](https://github.com/rancher/terraform-aws-rke2/commit/c39b97bf73f7a0beeaa5cc8b97c6bdc5f22982f2))
* remove update script and add dependabot config ([#250](https://github.com/rancher/terraform-aws-rke2/issues/250)) ([8beafa5](https://github.com/rancher/terraform-aws-rke2/commit/8beafa5f771f1b6a3d7706d2459961392b974108))
* resolve nested heredoc keyword collision in sles prep scripts ([#291](https://github.com/rancher/terraform-aws-rke2/issues/291)) ([beb556a](https://github.com/rancher/terraform-aws-rke2/commit/beb556abae53c718f1dc8c6d0878152238741bbd))
* resolve nested heredoc keyword collisions across all prep scripts ([#292](https://github.com/rancher/terraform-aws-rke2/issues/292)) ([966de37](https://github.com/rancher/terraform-aws-rke2/commit/966de378f613171598eb5af1adb448279e705714))
* run release-please outside of CI container ([#249](https://github.com/rancher/terraform-aws-rke2/issues/249)) ([5e7ffb7](https://github.com/rancher/terraform-aws-rke2/commit/5e7ffb7a3ec56d3ac3ca1a16e1c4f87b647d998a))
* simplify dev process and relax commit message validation ([#282](https://github.com/rancher/terraform-aws-rke2/issues/282)) ([7b9a3d0](https://github.com/rancher/terraform-aws-rke2/commit/7b9a3d0c917769e28c42d134a4be547160a70ae3))
* support --no-color flag in test runner script ([#280](https://github.com/rancher/terraform-aws-rke2/issues/280)) ([8f5cdf3](https://github.com/rancher/terraform-aws-rke2/commit/8f5cdf36041eeb77355c151f13d637f47b6d8139))
* support NetworkManager and Wicked dynamically for SUSE IPv6 ([#289](https://github.com/rancher/terraform-aws-rke2/issues/289)) ([cf3bebc](https://github.com/rancher/terraform-aws-rke2/commit/cf3bebc7457f5a26e4eaa6bb69d4bdc829a3bbf9))
* support transactional-update in multi-linux prep script ([#288](https://github.com/rancher/terraform-aws-rke2/issues/288)) ([ab78626](https://github.com/rancher/terraform-aws-rke2/commit/ab786268546c44c8d6f07ba29b903a98e2924a43))
* this forces the release workflow to use the ci container ([#247](https://github.com/rancher/terraform-aws-rke2/issues/247)) ([4e6f67c](https://github.com/rancher/terraform-aws-rke2/commit/4e6f67c78883761aa46a4c9effb2158d2429879e))
* update agentic rules and plans, update workflow dependencies ([#245](https://github.com/rancher/terraform-aws-rke2/issues/245)) ([f1adf1b](https://github.com/rancher/terraform-aws-rke2/commit/f1adf1b70d7887141b599c6231e3447f208c231c))
* update rancher/access/aws requirement from v4.0.2 to 4.0.5 in /test/test_relay ([#260](https://github.com/rancher/terraform-aws-rke2/issues/260)) ([8429357](https://github.com/rancher/terraform-aws-rke2/commit/842935772ec80d6133f0b8695ab65b7ffaddfbe8))
* update rancher/access/aws requirement from v4.0.3 to 4.0.5 ([#255](https://github.com/rancher/terraform-aws-rke2/issues/255)) ([93cfe4b](https://github.com/rancher/terraform-aws-rke2/commit/93cfe4bbecb23ce841a03d229c1dbfb5238baac9))
* update rancher/rke2-config/local requirement from v1.0.1 to 1.0.3 ([#253](https://github.com/rancher/terraform-aws-rke2/issues/253)) ([950111c](https://github.com/rancher/terraform-aws-rke2/commit/950111c9826d8fc121030b97d2ed5b24a636c31d))
* update rancher/rke2-download/github requirement from v1.0.1 to 1.0.2 ([#251](https://github.com/rancher/terraform-aws-rke2/issues/251)) ([9f5bdb1](https://github.com/rancher/terraform-aws-rke2/commit/9f5bdb1db3e478a02d0007dff3fde2bf11247a44))
* update rancher/rke2-install/null requirement from v1.3.3 to 1.3.4 ([#254](https://github.com/rancher/terraform-aws-rke2/issues/254)) ([6e46824](https://github.com/rancher/terraform-aws-rke2/commit/6e46824e735f77ebbb8740ff3f04b45879ea9b9d))
* update rancher/server/aws requirement from v2.0.1 to 2.0.3 in /test/test_relay ([#259](https://github.com/rancher/terraform-aws-rke2/issues/259)) ([0de1258](https://github.com/rancher/terraform-aws-rke2/commit/0de1258e0db08bdfa8552ac4b2d0d79e0f1aabc3))
* update rancher/server/aws requirement from v2.0.2 to 2.0.3 ([#252](https://github.com/rancher/terraform-aws-rke2/issues/252)) ([8132093](https://github.com/rancher/terraform-aws-rke2/commit/81320939a5d49330b0e80f28f6d5d98270c1ff8e))
* upgrade public modules and workflow actions ([#281](https://github.com/rancher/terraform-aws-rke2/issues/281)) ([661f21f](https://github.com/rancher/terraform-aws-rke2/commit/661f21fbc5e53778e1f140fab23a6e4b190debdd))
* upgrade test dependencies, add new go dependency workflow ([#241](https://github.com/rancher/terraform-aws-rke2/issues/241)) ([6a9e465](https://github.com/rancher/terraform-aws-rke2/commit/6a9e465145ee5aebe166a78f795247583f97e6a2))
* use inner heredoc for prep script in dynamic layout inputs ([#293](https://github.com/rancher/terraform-aws-rke2/issues/293)) ([e2508b2](https://github.com/rancher/terraform-aws-rke2/commit/e2508b2b0e3c3f246f37f448b1e3fc9553e990f3))
* use portable relative path for examples template_path ([#286](https://github.com/rancher/terraform-aws-rke2/issues/286)) ([17ce0fd](https://github.com/rancher/terraform-aws-rke2/commit/17ce0fdab3903956049d4dda908ae78184a2ae4b))

## [3.0.0](https://github.com/rancher/terraform-aws-rke2/compare/v2.0.0...v3.0.0) (2026-05-12)


### ⚠ BREAKING CHANGES

* update modules and resolve dependency chain vulnerabilities ([#238](https://github.com/rancher/terraform-aws-rke2/issues/238))

### Bug Fixes

* Add FOSSA scanning workflow ([#235](https://github.com/rancher/terraform-aws-rke2/issues/235)) ([0e7b5a3](https://github.com/rancher/terraform-aws-rke2/commit/0e7b5a3b4786bb14973b3b35515297ea0e23750f))
* Pin GH Actions to commit sha ([#236](https://github.com/rancher/terraform-aws-rke2/issues/236)) ([450d40f](https://github.com/rancher/terraform-aws-rke2/commit/450d40ff54f0cf4446889d8215509fea0b4c9fbd))
* update modules and resolve dependency chain vulnerabilities ([#238](https://github.com/rancher/terraform-aws-rke2/issues/238)) ([d60c5a4](https://github.com/rancher/terraform-aws-rke2/commit/d60c5a40509ad0effa115513a596b38a39f519ad))

## [2.0.0](https://github.com/rancher/terraform-aws-rke2/compare/v1.2.6...v2.0.0) (2025-07-23)


### ⚠ BREAKING CHANGES

* update access module to version 4.0.0 ([#233](https://github.com/rancher/terraform-aws-rke2/issues/233))

### Bug Fixes

* update access module to version 4.0.0 ([#233](https://github.com/rancher/terraform-aws-rke2/issues/233)) ([75c340e](https://github.com/rancher/terraform-aws-rke2/commit/75c340e817d7d10eab5a7d3aca47f70c096f8a11))

## [1.2.6](https://github.com/rancher/terraform-aws-rke2/compare/v1.2.5...v1.2.6) (2025-05-07)


### Bug Fixes

* update access mod ([#229](https://github.com/rancher/terraform-aws-rke2/issues/229)) ([842010a](https://github.com/rancher/terraform-aws-rke2/commit/842010a54a11d65b823f2c2c8418958c911fd13d))

## [1.2.5](https://github.com/rancher/terraform-aws-rke2/compare/v1.2.4...v1.2.5) (2025-05-06)


### Bug Fixes

* update access module ([#227](https://github.com/rancher/terraform-aws-rke2/issues/227)) ([c9d8446](https://github.com/rancher/terraform-aws-rke2/commit/c9d84467c62447ebe2dbcc73935ad3c292ea6423))

## [1.2.4](https://github.com/rancher/terraform-aws-rke2/compare/v1.2.3...v1.2.4) (2025-05-05)


### Bug Fixes

* update server module ([#225](https://github.com/rancher/terraform-aws-rke2/issues/225)) ([79deb3a](https://github.com/rancher/terraform-aws-rke2/commit/79deb3ab1011067a44fc89a5df8b49af56bae184))

## [1.2.3](https://github.com/rancher/terraform-aws-rke2/compare/v1.2.2...v1.2.3) (2025-05-02)


### Bug Fixes

* expose server security group ([#223](https://github.com/rancher/terraform-aws-rke2/issues/223)) ([49dc239](https://github.com/rancher/terraform-aws-rke2/commit/49dc2392978d0ae2d2c82bca84c8cb96a9511635))

## [1.2.2](https://github.com/rancher/terraform-aws-rke2/compare/v1.2.1...v1.2.2) (2025-04-16)


### Bug Fixes

* update install mod to get debug mode ([#221](https://github.com/rancher/terraform-aws-rke2/issues/221)) ([e19f164](https://github.com/rancher/terraform-aws-rke2/commit/e19f16479fea76c7b25b1294ff72013ef77140c7))

## [1.2.1](https://github.com/rancher/terraform-aws-rke2/compare/v1.2.0...v1.2.1) (2025-04-03)


### Bug Fixes

* update default operating system ([#219](https://github.com/rancher/terraform-aws-rke2/issues/219)) ([514883e](https://github.com/rancher/terraform-aws-rke2/commit/514883e88aa1b86473f384423dc998c9cc5197b8))

## [1.2.0](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.11...v1.2.0) (2025-03-24)


### Features

* upgrade modules and update test framework ([#215](https://github.com/rancher/terraform-aws-rke2/issues/215)) ([e9c8b31](https://github.com/rancher/terraform-aws-rke2/commit/e9c8b318acf3f39079ac63af45c5992cc10cfcf7))


### Bug Fixes

* remove lock file ([#218](https://github.com/rancher/terraform-aws-rke2/issues/218)) ([82abe92](https://github.com/rancher/terraform-aws-rke2/commit/82abe92d68bb3d099cbeb8866f1734e2f2e88bd4))
* remove version constraints ([#214](https://github.com/rancher/terraform-aws-rke2/issues/214)) ([ba7395b](https://github.com/rancher/terraform-aws-rke2/commit/ba7395b09f398f19b7b215bbf00512b9f0076684))
* try to resolve exit 126 errors ([#217](https://github.com/rancher/terraform-aws-rke2/issues/217)) ([bbf8289](https://github.com/rancher/terraform-aws-rke2/commit/bbf8289bd7d906a8367e9234643317825d696c92))

## [1.1.11](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.10...v1.1.11) (2024-10-16)


### Bug Fixes

* upgrade access to v3.1.11 ([#212](https://github.com/rancher/terraform-aws-rke2/issues/212)) ([bf72dd6](https://github.com/rancher/terraform-aws-rke2/commit/bf72dd6fb74538006b46ad7070f13b539b2be7f6))

## [1.1.10](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.9...v1.1.10) (2024-10-11)


### Bug Fixes

* add domain object to outputs ([#209](https://github.com/rancher/terraform-aws-rke2/issues/209)) ([65d9b5a](https://github.com/rancher/terraform-aws-rke2/commit/65d9b5a2f4d7c2d0e677fccbdc76c675ad56a79f))
* update environment documentation ([#211](https://github.com/rancher/terraform-aws-rke2/issues/211)) ([950ed18](https://github.com/rancher/terraform-aws-rke2/commit/950ed1821a8b8d2c1b39e07bb1c5f7d5d5216c2e))

## [1.1.9](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.8...v1.1.9) (2024-10-09)


### Bug Fixes

* upgrade access module ([#207](https://github.com/rancher/terraform-aws-rke2/issues/207)) ([857d72f](https://github.com/rancher/terraform-aws-rke2/commit/857d72f2531bae608e8a29e33f368cf78073241d))

## [1.1.8](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.7...v1.1.8) (2024-10-08)


### Bug Fixes

* upgrade project module ([#205](https://github.com/rancher/terraform-aws-rke2/issues/205)) ([2c03b40](https://github.com/rancher/terraform-aws-rke2/commit/2c03b408f23cc61f3e85a2f7e3a7258d23b4fcb8))

## [1.1.7](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.6...v1.1.7) (2024-09-19)


### Bug Fixes

* upgrade access module ([#203](https://github.com/rancher/terraform-aws-rke2/issues/203)) ([e3e79dd](https://github.com/rancher/terraform-aws-rke2/commit/e3e79dd69d31339fa6e2c2df1089e46ef345ab67))

## [1.1.6](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.5...v1.1.6) (2024-09-14)


### Bug Fixes

* extend the life of the test token ([#202](https://github.com/rancher/terraform-aws-rke2/issues/202)) ([567ae12](https://github.com/rancher/terraform-aws-rke2/commit/567ae12f4537c9739ee30aab699ce8380068c133))
* increasing token timeout ([#201](https://github.com/rancher/terraform-aws-rke2/issues/201)) ([b2e7dc3](https://github.com/rancher/terraform-aws-rke2/commit/b2e7dc3c5afe4197739221105e6fd61985b93617))
* target group list should be empty not null ([#199](https://github.com/rancher/terraform-aws-rke2/issues/199)) ([a3c2ed2](https://github.com/rancher/terraform-aws-rke2/commit/a3c2ed2d823daed2cd57ce774a8b6c2ed8e4c421))

## [1.1.5](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.4...v1.1.5) (2024-09-13)


### Bug Fixes

* enable a dual stack test ([#197](https://github.com/rancher/terraform-aws-rke2/issues/197)) ([a6f61a0](https://github.com/rancher/terraform-aws-rke2/commit/a6f61a0cb13194a36bc8b6bdf6ec0dd2ddcecaca))

## [1.1.4](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.3...v1.1.4) (2024-09-12)


### Bug Fixes

* handle null load balanced addresses ([#195](https://github.com/rancher/terraform-aws-rke2/issues/195)) ([7901f8b](https://github.com/rancher/terraform-aws-rke2/commit/7901f8b04a12772046fd191ffc87f00b651d129c))

## [1.1.3](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.2...v1.1.3) (2024-09-06)


### Bug Fixes

* upgrade to latest project module version ([#193](https://github.com/rancher/terraform-aws-rke2/issues/193)) ([55d3f07](https://github.com/rancher/terraform-aws-rke2/commit/55d3f074e2d8acf50ada1787cfdddc0979639611))

## [1.1.2](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.1...v1.1.2) (2024-09-04)


### Bug Fixes

* use full address for network ([#191](https://github.com/rancher/terraform-aws-rke2/issues/191)) ([ed1e3e3](https://github.com/rancher/terraform-aws-rke2/commit/ed1e3e3ca9e126675049d40c09736b3e5ab5d8f0))

## [1.1.1](https://github.com/rancher/terraform-aws-rke2/compare/v1.1.0...v1.1.1) (2024-09-03)


### Bug Fixes

* force failure and add key ([#189](https://github.com/rancher/terraform-aws-rke2/issues/189)) ([2f0eb9f](https://github.com/rancher/terraform-aws-rke2/commit/2f0eb9fb5d0769ffcda598ab94c86f58d17a4ab4))

## [1.1.0](https://github.com/rancher/terraform-aws-rke2/compare/v1.0.0...v1.1.0) (2024-08-30)


### Features

* update images and add tests  ([#176](https://github.com/rancher/terraform-aws-rke2/issues/176)) ([34ea8ed](https://github.com/rancher/terraform-aws-rke2/commit/34ea8ed4dc162502d70b3215b847d838bb5d99c6))


### Bug Fixes

* add all necessary tests back in ([#188](https://github.com/rancher/terraform-aws-rke2/issues/188)) ([3a52356](https://github.com/rancher/terraform-aws-rke2/commit/3a52356c361ac8e80db2dfdef5a115cd381d2164))
* hard code environment and fix log name ([#187](https://github.com/rancher/terraform-aws-rke2/issues/187)) ([778f948](https://github.com/rancher/terraform-aws-rke2/commit/778f948cacdf79708b02120c76251bafc0643a77))
* pass owner through test relay ([#185](https://github.com/rancher/terraform-aws-rke2/issues/185)) ([387231d](https://github.com/rancher/terraform-aws-rke2/commit/387231de92e92975f754ac16dfbaa83d7ddf8f5a))
* try exporting the environment variables ([#184](https://github.com/rancher/terraform-aws-rke2/issues/184)) ([0b85a98](https://github.com/rancher/terraform-aws-rke2/commit/0b85a986c754f70658d35b825a171a910e8abd7d))
* try only high availability ([#183](https://github.com/rancher/terraform-aws-rke2/issues/183)) ([80d7f70](https://github.com/rancher/terraform-aws-rke2/commit/80d7f70181bf7cbd6bf491907590039e89f17a4b))
* try only one test ([#182](https://github.com/rancher/terraform-aws-rke2/issues/182)) ([89f3be5](https://github.com/rancher/terraform-aws-rke2/commit/89f3be5c4b8e115cefe38c66877e8c19b7ee9ca2))

## [1.0.0](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.22...v1.0.0) (2024-06-12)


### ⚠ BREAKING CHANGES

* test for release ([#162](https://github.com/rancher/terraform-aws-rke2/issues/162))

### Bug Fixes

* check for required variables ([#160](https://github.com/rancher/terraform-aws-rke2/issues/160)) ([d26a2b4](https://github.com/rancher/terraform-aws-rke2/commit/d26a2b4e4b5a8e386bd349a40e5a3683de09acc7))
* ignore error if directory already exists ([#163](https://github.com/rancher/terraform-aws-rke2/issues/163)) ([410cea0](https://github.com/rancher/terraform-aws-rke2/commit/410cea0f8afc522643c17ab2ca6ee094b1ea2024))
* increase timeouts ([#164](https://github.com/rancher/terraform-aws-rke2/issues/164)) ([d53f729](https://github.com/rancher/terraform-aws-rke2/commit/d53f729582f76e9b5080d258b0fccfbb9a239621))
* keep owner ([#161](https://github.com/rancher/terraform-aws-rke2/issues/161)) ([3e236c5](https://github.com/rancher/terraform-aws-rke2/commit/3e236c58802336f3abf78f3db53367a5b4bb5d45))
* make sure data exists ([#158](https://github.com/rancher/terraform-aws-rke2/issues/158)) ([7f2069a](https://github.com/rancher/terraform-aws-rke2/commit/7f2069ad85c743cb3436f879b483b99e5abb61e0))
* rearrange tests ([#156](https://github.com/rancher/terraform-aws-rke2/issues/156)) ([ef2aded](https://github.com/rancher/terraform-aws-rke2/commit/ef2adeda66a863890c5ba2864ccc7d9dff5155e4))
* remove super user do ([#157](https://github.com/rancher/terraform-aws-rke2/issues/157)) ([81290d4](https://github.com/rancher/terraform-aws-rke2/commit/81290d4bde20a105b5c369e37544c69eb3ba29d1))
* simplify test script ([#165](https://github.com/rancher/terraform-aws-rke2/issues/165)) ([4c349c8](https://github.com/rancher/terraform-aws-rke2/commit/4c349c87ac2e4122a0cfd81e474884bf1df9203e))
* try a different test ([#159](https://github.com/rancher/terraform-aws-rke2/issues/159)) ([35cff52](https://github.com/rancher/terraform-aws-rke2/commit/35cff52e1cd8de8137fdbee77a0d5ae50f852532))
* update to the latest module versions ([#152](https://github.com/rancher/terraform-aws-rke2/issues/152)) ([1e71774](https://github.com/rancher/terraform-aws-rke2/commit/1e71774f2f50518adedb789772c58e095f294383))


### Code Refactoring

* test for release ([#162](https://github.com/rancher/terraform-aws-rke2/issues/162)) ([228775b](https://github.com/rancher/terraform-aws-rke2/commit/228775b153518739b8f8dcaf3f8473df524807e4))

## [0.1.22](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.21...v0.1.22) (2024-03-14)


### Bug Fixes

* upgrade to the latest server mod ([#146](https://github.com/rancher/terraform-aws-rke2/issues/146)) ([d162bed](https://github.com/rancher/terraform-aws-rke2/commit/d162bed9c36d29108bea86c23a0f8fa0266bd31f))

## [0.1.21](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.20...v0.1.21) (2024-03-14)


### Bug Fixes

* update server mod ([#144](https://github.com/rancher/terraform-aws-rke2/issues/144)) ([c982b1f](https://github.com/rancher/terraform-aws-rke2/commit/c982b1fefe5fcbd1d41f2caa5672a7ce768426f9))

## [0.1.20](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.19...v0.1.20) (2024-03-09)


### Bug Fixes

* Update mods ([#141](https://github.com/rancher/terraform-aws-rke2/issues/141)) ([2e14c9e](https://github.com/rancher/terraform-aws-rke2/commit/2e14c9e02eb416c4fbe791e344a51f4483df4423))
* use zipmap to avoid ambiguous map ([#143](https://github.com/rancher/terraform-aws-rke2/issues/143)) ([13389d9](https://github.com/rancher/terraform-aws-rke2/commit/13389d9c1a7906abef249782c090291756a60ca8))

## [0.1.19](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.18...v0.1.19) (2024-02-13)


### Bug Fixes

* dont reboot during cloud-init ([#138](https://github.com/rancher/terraform-aws-rke2/issues/138)) ([2278091](https://github.com/rancher/terraform-aws-rke2/commit/2278091d6cdbc1292887e8d797aed99e77f87c9e))
* set tf req and update mods ([#136](https://github.com/rancher/terraform-aws-rke2/issues/136)) ([e778143](https://github.com/rancher/terraform-aws-rke2/commit/e778143ce4dc4d2d66521f12a8fd93ea2b9ff439))

## [0.1.18](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.17...v0.1.18) (2024-02-07)


### Bug Fixes

* update modules and add public ip flag ([#129](https://github.com/rancher/terraform-aws-rke2/issues/129)) ([59415f9](https://github.com/rancher/terraform-aws-rke2/commit/59415f9593ff4643af1c84ef2ca4d42dcd6d9722))

## [0.1.17](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.16...v0.1.17) (2024-02-06)


### Bug Fixes

* add gitleaks and fix update workflow ([#122](https://github.com/rancher/terraform-aws-rke2/issues/122)) ([9ab8b27](https://github.com/rancher/terraform-aws-rke2/commit/9ab8b275a216057701b03e8b4eb4b67627070b99))
* bump actions/cache from 3 to 4 ([#114](https://github.com/rancher/terraform-aws-rke2/issues/114)) ([7a5f17e](https://github.com/rancher/terraform-aws-rke2/commit/7a5f17ecb8a22ab93ad83453cc5d26e6d32415d2))
* bump peter-evans/create-or-update-comment from 3 to 4 ([#116](https://github.com/rancher/terraform-aws-rke2/issues/116)) ([4d592d0](https://github.com/rancher/terraform-aws-rke2/commit/4d592d0406f836f7fb12dd403c820770c3768407))
* pass gpg information through to updatecli ([#124](https://github.com/rancher/terraform-aws-rke2/issues/124)) ([9744a85](https://github.com/rancher/terraform-aws-rke2/commit/9744a85436fffae29598d753b6370b80ed947fb9))
* update rancher/access/aws requirement from v1.0.0 to 1.0.1 ([#126](https://github.com/rancher/terraform-aws-rke2/issues/126)) ([5b36721](https://github.com/rancher/terraform-aws-rke2/commit/5b367212aa92efcc999c1546035f869ab0beea14))
* upgrade mod patches ([#128](https://github.com/rancher/terraform-aws-rke2/issues/128)) ([b76ad5e](https://github.com/rancher/terraform-aws-rke2/commit/b76ad5ef59515c145bde7e59aa16b278566d212b))
* use gpg key instead of token ([#123](https://github.com/rancher/terraform-aws-rke2/issues/123)) ([f8ebfff](https://github.com/rancher/terraform-aws-rke2/commit/f8ebfffc1e862a70776663188ed2b50007aa9b83))

## [0.1.16](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.15...v0.1.16) (2024-01-30)


### Bug Fixes

* update yaml query and specify GPG token properly ([#119](https://github.com/rancher/terraform-aws-rke2/issues/119)) ([5e73cf7](https://github.com/rancher/terraform-aws-rke2/commit/5e73cf714d0423a4159f0bce39847167a5b66223))

## [0.1.15](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.14...v0.1.15) (2024-01-29)


### Bug Fixes

* update access and server mods ([#117](https://github.com/rancher/terraform-aws-rke2/issues/117)) ([591dcd5](https://github.com/rancher/terraform-aws-rke2/commit/591dcd590c54fe57d82c96dbdf7895913f7026cc))

## [0.1.14](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.13...v0.1.14) (2024-01-12)


### Bug Fixes

* update the access module to 0.1.4 ([#111](https://github.com/rancher/terraform-aws-rke2/issues/111)) ([4bbf7a0](https://github.com/rancher/terraform-aws-rke2/commit/4bbf7a0a56a1136e3aa49ac0f5a7723294b8222c))
* upgrade install, fix tests to deal with latest not stable ([#113](https://github.com/rancher/terraform-aws-rke2/issues/113)) ([2ae7005](https://github.com/rancher/terraform-aws-rke2/commit/2ae70050eac12365e369a322975acd67ebcf82a9))

## [0.1.13](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.12...v0.1.13) (2023-12-19)


### Bug Fixes

* updatecli should use a public key for a loaded private key ([#108](https://github.com/rancher/terraform-aws-rke2/issues/108)) ([eca825e](https://github.com/rancher/terraform-aws-rke2/commit/eca825e293497fb59e73edaed6e6a75aa245bda9))

## [0.1.12](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.11...v0.1.12) (2023-12-15)


### Bug Fixes

* add a small line to validate leftover findings ([#79](https://github.com/rancher/terraform-aws-rke2/issues/79)) ([36fca7a](https://github.com/rancher/terraform-aws-rke2/commit/36fca7af899d1f85675159e97ecfa4145d2a92e9))
* add aws auth to cleanup ([#85](https://github.com/rancher/terraform-aws-rke2/issues/85)) ([bb01545](https://github.com/rancher/terraform-aws-rke2/commit/bb01545a49c134d320e193fb943cc202dd8dd374))
* add body func ([#94](https://github.com/rancher/terraform-aws-rke2/issues/94)) ([62b5b2a](https://github.com/rancher/terraform-aws-rke2/commit/62b5b2acd835dd605f240faf2b9a87f21b13afcb))
* add filter for workflows in progress ([#102](https://github.com/rancher/terraform-aws-rke2/issues/102)) ([e96b616](https://github.com/rancher/terraform-aws-rke2/commit/e96b6166eb95b2409c8d315b92b1f31a952113fc))
* add id to names in examples and add quotes to json for issue ([#95](https://github.com/rancher/terraform-aws-rke2/issues/95)) ([f36ffe4](https://github.com/rancher/terraform-aws-rke2/commit/f36ffe49cb5a07405294664dfb4cad6730c264b0))
* add missing pipe ([#83](https://github.com/rancher/terraform-aws-rke2/issues/83)) ([8af3667](https://github.com/rancher/terraform-aws-rke2/commit/8af36670799ed39fc70b40e53be8a77b6fd1c9f2))
* add output to issue ([#90](https://github.com/rancher/terraform-aws-rke2/issues/90)) ([358e5e4](https://github.com/rancher/terraform-aws-rke2/commit/358e5e4370020350585f03ac8d394cd90e5643ca))
* add output to workflow ([#91](https://github.com/rancher/terraform-aws-rke2/issues/91)) ([0d126c4](https://github.com/rancher/terraform-aws-rke2/commit/0d126c463fb5775bae4bf9f2f5f88aaed00d1eb0))
* break down leftovers script into functions and add output ([#93](https://github.com/rancher/terraform-aws-rke2/issues/93)) ([57fb1cb](https://github.com/rancher/terraform-aws-rke2/commit/57fb1cbf56b195c5d446543e5dae2506e419764d))
* echo instead of return values in bash funcs ([#96](https://github.com/rancher/terraform-aws-rke2/issues/96)) ([57215ee](https://github.com/rancher/terraform-aws-rke2/commit/57215ee17bf6e9722cc7fe4582f1638662e0362c))
* filter ids and improve workflow names ([#81](https://github.com/rancher/terraform-aws-rke2/issues/81)) ([a59cb1c](https://github.com/rancher/terraform-aws-rke2/commit/a59cb1cd5e1f1a4bced3f86662a13956ce4d038f))
* jq needs a query ([#100](https://github.com/rancher/terraform-aws-rke2/issues/100)) ([55bd936](https://github.com/rancher/terraform-aws-rke2/commit/55bd93679b853a2f78ce28f6292ced7041261594))
* put all jq in one line ([#82](https://github.com/rancher/terraform-aws-rke2/issues/82)) ([97872a6](https://github.com/rancher/terraform-aws-rke2/commit/97872a61770edabe09d05477b231e8f633bbb7bc))
* remove lines from echos and all line feeds in json ([#99](https://github.com/rancher/terraform-aws-rke2/issues/99)) ([2ef6c3b](https://github.com/rancher/terraform-aws-rke2/commit/2ef6c3bd2f10716a70ce8259a6e752d291e51941))
* single quote ids ([#84](https://github.com/rancher/terraform-aws-rke2/issues/84)) ([3bb6ac6](https://github.com/rancher/terraform-aws-rke2/commit/3bb6ac69042dab2308dbcbc9c2fea352efb2e204))
* try using a file to process auth issues from leftovers ([#86](https://github.com/rancher/terraform-aws-rke2/issues/86)) ([bad1f5b](https://github.com/rancher/terraform-aws-rke2/commit/bad1f5bca7ebd4fd9d39a7757d09252c19659a1d))
* use file ([#98](https://github.com/rancher/terraform-aws-rke2/issues/98)) ([1a41f88](https://github.com/rancher/terraform-aws-rke2/commit/1a41f884343cddd7fbc267c0998daef01e3787ab))
* use file to hold data ([#97](https://github.com/rancher/terraform-aws-rke2/issues/97)) ([a785f03](https://github.com/rancher/terraform-aws-rke2/commit/a785f037c67723c156fdbc39b205d43c5ed31e8a))

## [0.1.11](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.10...v0.1.11) (2023-12-14)


### Bug Fixes

* introduce leftovers and configure updatecli to sign commits ([#77](https://github.com/rancher/terraform-aws-rke2/issues/77)) ([f0d3004](https://github.com/rancher/terraform-aws-rke2/commit/f0d300437231090d0da5cf403c2d73561467131d))

## [0.1.10](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.9...v0.1.10) (2023-12-12)


### Bug Fixes

* add live-example-rpm ([#73](https://github.com/rancher/terraform-aws-rke2/issues/73)) ([b67d240](https://github.com/rancher/terraform-aws-rke2/commit/b67d240e6d7823a21330001334ea7918b21ae524))
* bump actions/setup-go from 4 to 5 ([#71](https://github.com/rancher/terraform-aws-rke2/issues/71)) ([130b7fb](https://github.com/rancher/terraform-aws-rke2/commit/130b7fbf41a5787f61933ee367c47e2aa96368d1))
* update access mod ([#74](https://github.com/rancher/terraform-aws-rke2/issues/74)) ([97b6615](https://github.com/rancher/terraform-aws-rke2/commit/97b66159f69103db04776267433483f131ec940b))
* use proper default branch for Go ([#75](https://github.com/rancher/terraform-aws-rke2/issues/75)) ([47a46a5](https://github.com/rancher/terraform-aws-rke2/commit/47a46a5f569af350291e37aaecfa4faac01f7772))

## [0.1.9](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.8...v0.1.9) (2023-12-08)


### Bug Fixes

* use local values rather than derived ones when possible ([#69](https://github.com/rancher/terraform-aws-rke2/issues/69)) ([c9099e4](https://github.com/rancher/terraform-aws-rke2/commit/c9099e42f7c06c1f4242a114a1040b2a68953284))

## [0.1.8](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.7...v0.1.8) (2023-12-07)


### Bug Fixes

* add a console password for troubleshooting using ec2 console ([#62](https://github.com/rancher/terraform-aws-rke2/issues/62)) ([ba81aaf](https://github.com/rancher/terraform-aws-rke2/commit/ba81aafcf4760654de58781b1a78441911173f29))
* bump google-github-actions/release-please-action from 3 to 4 ([#53](https://github.com/rancher/terraform-aws-rke2/issues/53)) ([edb0af4](https://github.com/rancher/terraform-aws-rke2/commit/edb0af44a821b924714aea37c88d506af553b4ab))
* fix prefix and remove unused name ([#68](https://github.com/rancher/terraform-aws-rke2/issues/68)) ([c5578e7](https://github.com/rancher/terraform-aws-rke2/commit/c5578e7b73dfa7537b3e2c6fd404102e8d478a14))
* increase timeout to 15 min ([#56](https://github.com/rancher/terraform-aws-rke2/issues/56)) ([2ba0a5f](https://github.com/rancher/terraform-aws-rke2/commit/2ba0a5fdc5062295b3bf3dba87e978a86936236d))
* install nix after restoring cache ([#64](https://github.com/rancher/terraform-aws-rke2/issues/64)) ([ef23060](https://github.com/rancher/terraform-aws-rke2/commit/ef23060995ad2cdeed168ace3eb1aa7005798973))
* remove nix cache operations ([#57](https://github.com/rancher/terraform-aws-rke2/issues/57)) ([a8ab72f](https://github.com/rancher/terraform-aws-rke2/commit/a8ab72ffc21b208479285eee2a056ab2371081ad))
* remove the id from the name in examples ([#67](https://github.com/rancher/terraform-aws-rke2/issues/67)) ([00b0097](https://github.com/rancher/terraform-aws-rke2/commit/00b0097847619f608fed7aaa070861a46c1e32d2))
* remove the release title specification ([#59](https://github.com/rancher/terraform-aws-rke2/issues/59)) ([b5052f5](https://github.com/rancher/terraform-aws-rke2/commit/b5052f532e119e0f50fd69eade0331cd577fd706))
* set permissions on /nix/store after setting owner ([#60](https://github.com/rancher/terraform-aws-rke2/issues/60)) ([0f38efa](https://github.com/rancher/terraform-aws-rke2/commit/0f38efa08cd769d2f03a27d8e609c151404892b6))
* temp set the ec2 console password using passwd in example ([#63](https://github.com/rancher/terraform-aws-rke2/issues/63)) ([eb0400b](https://github.com/rancher/terraform-aws-rke2/commit/eb0400b0e2adc41794b084414edc5017179d82cd))
* troubleshoot configs ([#58](https://github.com/rancher/terraform-aws-rke2/issues/58)) ([ffea124](https://github.com/rancher/terraform-aws-rke2/commit/ffea1249c3383403b93824cbe3d8d44240a5cfb4))
* try to make ci and local environment match more closely ([#65](https://github.com/rancher/terraform-aws-rke2/issues/65)) ([7b3a5c4](https://github.com/rancher/terraform-aws-rke2/commit/7b3a5c44753e3667861587627afc921fe4141585))
* update install mod to 0.3.3 ([#66](https://github.com/rancher/terraform-aws-rke2/issues/66)) ([f74df00](https://github.com/rancher/terraform-aws-rke2/commit/f74df00c9d63e61a902ed4fa5052efe715ed871d))
* update mods and surface new options ([#55](https://github.com/rancher/terraform-aws-rke2/issues/55)) ([3a8413f](https://github.com/rancher/terraform-aws-rke2/commit/3a8413fa04789d52d88437c5067f3becdec56d2c))
* upgrade install mod to v0.3 ([#50](https://github.com/rancher/terraform-aws-rke2/issues/50)) ([5e4d599](https://github.com/rancher/terraform-aws-rke2/commit/5e4d5999777b7a61b7eb17131fa1157766ae3add))
* use sudo to ensure nix store path ([#61](https://github.com/rancher/terraform-aws-rke2/issues/61)) ([aefb483](https://github.com/rancher/terraform-aws-rke2/commit/aefb483bd9424d7b0a29c1d9592268524f7d47f1))
* use the file function to get the extra config content ([#52](https://github.com/rancher/terraform-aws-rke2/issues/52)) ([d461a3b](https://github.com/rancher/terraform-aws-rke2/commit/d461a3b2b81da5c548c03cfe90b7b905c1cac36c))

## [0.1.7](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.6...v0.1.7) (2023-11-30)


### Bug Fixes

* Upgrade access 1.1 ([#48](https://github.com/rancher/terraform-aws-rke2/issues/48)) ([50abf20](https://github.com/rancher/terraform-aws-rke2/commit/50abf20d43a55c93c1d4afee6168cf1447f3d44c))

## [0.1.6](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.5...v0.1.6) (2023-11-28)


### Bug Fixes

* upgrade config mod ([#46](https://github.com/rancher/terraform-aws-rke2/issues/46)) ([868b8a1](https://github.com/rancher/terraform-aws-rke2/commit/868b8a1f5b5107ab97ae22498578cb78c1f6f395))

## [0.1.5](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.4...v0.1.5) (2023-11-28)


### Bug Fixes

* update install mod and configure generated files ([#43](https://github.com/rancher/terraform-aws-rke2/issues/43)) ([acc03b9](https://github.com/rancher/terraform-aws-rke2/commit/acc03b954aaf4605e6df7c64aac5f33ec71000c6))
* upgrade the github provider, skip .42 ([#45](https://github.com/rancher/terraform-aws-rke2/issues/45)) ([7119ea8](https://github.com/rancher/terraform-aws-rke2/commit/7119ea871f29cf983a46ced7008b6c90185d73eb))

## [0.1.4](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.3...v0.1.4) (2023-11-10)


### Bug Fixes

* add 'Job' tag to all resources ([#42](https://github.com/rancher/terraform-aws-rke2/issues/42)) ([e99caef](https://github.com/rancher/terraform-aws-rke2/commit/e99caef1ec0d505db91e152194677eb6d8eef658))
* add write-all to updatecli workflow ([#41](https://github.com/rancher/terraform-aws-rke2/issues/41)) ([07106b5](https://github.com/rancher/terraform-aws-rke2/commit/07106b59db2baf84890f670438308ee98080c384))
* updatecli repoid typo fixed ([#39](https://github.com/rancher/terraform-aws-rke2/issues/39)) ([e9d2a9a](https://github.com/rancher/terraform-aws-rke2/commit/e9d2a9aa509217d0c2c9f1142f3f6f180259a4e5))

## [0.1.3](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.2...v0.1.3) (2023-11-10)


### Bug Fixes

* add explicit token to terratest ([#34](https://github.com/rancher/terraform-aws-rke2/issues/34)) ([b775819](https://github.com/rancher/terraform-aws-rke2/commit/b775819e6d10b2ad7e84324d8ff1777b8c7a75d5))
* add github org to environment variables ([#37](https://github.com/rancher/terraform-aws-rke2/issues/37)) ([3b6c4b4](https://github.com/rancher/terraform-aws-rke2/commit/3b6c4b4a28a6a4f852737f1a2889c5c6267168c5))
* add terraform and leftovers to nix ([#32](https://github.com/rancher/terraform-aws-rke2/issues/32)) ([cd8998a](https://github.com/rancher/terraform-aws-rke2/commit/cd8998a9b115540c1d0958a3c2660da8fa9aacb1))
* add token to actions ([#36](https://github.com/rancher/terraform-aws-rke2/issues/36)) ([35cb61c](https://github.com/rancher/terraform-aws-rke2/commit/35cb61c5ca43282f115661d92d81e713dd120fc9))
* add user write to workflow token ([#35](https://github.com/rancher/terraform-aws-rke2/issues/35)) ([5aa3c79](https://github.com/rancher/terraform-aws-rke2/commit/5aa3c793fc447615be73306b9971b6bb403137f3))
* try adding all permissions ([#38](https://github.com/rancher/terraform-aws-rke2/issues/38)) ([46a3150](https://github.com/rancher/terraform-aws-rke2/commit/46a315016696c5d32e855bd33c3d3f0f911e22e5))

## [0.1.2](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.1...v0.1.2) (2023-10-31)


### Bug Fixes

* env typo ([#30](https://github.com/rancher/terraform-aws-rke2/issues/30)) ([eed6646](https://github.com/rancher/terraform-aws-rke2/commit/eed66465a325e7861767b077e0ad2c7e6daf6a71))

## [0.1.1](https://github.com/rancher/terraform-aws-rke2/compare/v0.1.0...v0.1.1) (2023-10-31)


### Bug Fixes

* point updatecli to main ([#28](https://github.com/rancher/terraform-aws-rke2/issues/28)) ([0de3804](https://github.com/rancher/terraform-aws-rke2/commit/0de38044d1d9fb5072501c762d2afc4561f71cca))

## [0.1.0](https://github.com/rancher/terraform-aws-rke2/compare/v0.0.4...v0.1.0) (2023-10-31)


### Features

* upgrate modules, fix tests, pin flake, add autoupdate ([6362595](https://github.com/rancher/terraform-aws-rke2/commit/63625950de28f2afc2b655b5fc215938a1b87c90))


### Bug Fixes

* add rpm test and new workflows ([faebe90](https://github.com/rancher/terraform-aws-rke2/commit/faebe907a8fa6600265708531621d85dd764537e))
* add warnings and suggestions to .envrc for first time contributors ([8284ff1](https://github.com/rancher/terraform-aws-rke2/commit/8284ff154bfd112f010674635b29319b2a8ef24e))
* create a vpc and subnet to make rpm install easier for new users and use us-east-1 ([9d04b02](https://github.com/rancher/terraform-aws-rke2/commit/9d04b02a8b0d90ace1c129e34e7a435320e437e4))
* range from server count to total count ([7151f14](https://github.com/rancher/terraform-aws-rke2/commit/7151f1473fa962500ae8f4834212f1a5859523da))
* typo in variable ([ccdaa96](https://github.com/rancher/terraform-aws-rke2/commit/ccdaa96d8906ccfcc81ad2f45a6cf0ba4ede05bb))
* upgrade internal modules ([7dae5e7](https://github.com/rancher/terraform-aws-rke2/commit/7dae5e7681ecc704772451ee94e65fc5c86c832e))
