# Changelog

## [1.0.0](https://github.com/erode-app/erode/compare/0.11.2...1.0.0) (2026-12-23)


### ⚠ BREAKING CHANGES

* require Node.js 26 and pin npm ([#392](https://github.com/erode-app/erode/issues/392))

### Features

* **core:** add adapter.likec4.project to select a project in multi-project workspaces ([#404](https://github.com/erode-app/erode/issues/404)) ([0a389fe](https://github.com/erode-app/erode/commit/0a389fe9c522e0a4b139b3d77ef96a3307df6d54))
* **core:** add opt-in LikeC4 model-edits patch strategy (ADR-012) ([#402](https://github.com/erode-app/erode/issues/402)) ([8402154](https://github.com/erode-app/erode/commit/840215480a73625e4f0de44712dd69e0d652ef70))
* **core:** include LikeC4 relationship technology, description and tags in drift prompt ([#397](https://github.com/erode-app/erode/issues/397)) ([e016952](https://github.com/erode-app/erode/commit/e0169520d07f654a1ced0f5402bd773dbf91fbf5))
* **core:** patch the LikeC4 file that declares the touched elements ([#403](https://github.com/erode-app/erode/issues/403)) ([672689f](https://github.com/erode-app/erode/commit/672689fa27918a55577d56f8b437ab96e1c7330d))
* **core:** surface LikeC4 validation warnings on model patches ([#394](https://github.com/erode-app/erode/issues/394)) ([09d3782](https://github.com/erode-app/erode/commit/09d3782d877fc5d9d6d2db40a9967ec6f9e342f4))
* **core:** use native structured output for JSON stages ([#413](https://github.com/erode-app/erode/issues/413)) ([b3a34dc](https://github.com/erode-app/erode/commit/b3a34dc5253598843865181759b13143ab2a898b))
* **core:** warn when the model targets a newer likec4 than erode bundles ([#399](https://github.com/erode-app/erode/issues/399)) ([f0a4784](https://github.com/erode-app/erode/commit/f0a47848b8b0524f644faa042b5ede68e6ca2630))


### Bug Fixes

* **core:** derive the CI gate from violations and keep PR content and credentials out of prompts ([#408](https://github.com/erode-app/erode/issues/408)) ([f8fc913](https://github.com/erode-app/erode/commit/f8fc91376e9fc203029609464c93ee4bc263e761))
* **core:** escape quotes and backslashes in LikeC4 patcher strings ([#395](https://github.com/erode-app/erode/issues/395)) ([599d6d8](https://github.com/erode-app/erode/commit/599d6d8a8de74e1be17b889a22bab82b05f28ecb))
* **core:** fail closed when LikeC4 DSL validation crashes ([#393](https://github.com/erode-app/erode/issues/393)) ([3276d42](https://github.com/erode-app/erode/commit/3276d4247db969c9c3907028dd55d8f3bef0c147))
* **core:** make LikeC4 patching string- and comment-aware and default to model-edits ([#410](https://github.com/erode-app/erode/issues/410)) ([d9d9097](https://github.com/erode-app/erode/commit/d9d909754b5e41655d3676c5fc981564f3cef48a))
* **core:** parse local diffs and repository URLs independently of git config and host ([#412](https://github.com/erode-app/erode/issues/412)) ([38d4961](https://github.com/erode-app/erode/commit/38d496106164c5e3c4f2e31a5b1b56735cce533c))
* **core:** read LikeC4 element descriptions from RichText objects ([#396](https://github.com/erode-app/erode/issues/396)) ([4b92c15](https://github.com/erode-app/erode/commit/4b92c1574bb10e3088b2c5f076d9d3162094b4f5))
* **core:** tighten component matching, diff line budget and relationship deduplication ([#409](https://github.com/erode-app/erode/issues/409)) ([79e083a](https://github.com/erode-app/erode/commit/79e083ae9d883d35e9fb473983e4ad745dcf874d))
* **core:** treat LikeC4 bidirectional relationships as declared both ways ([#398](https://github.com/erode-app/erode/issues/398)) ([0736505](https://github.com/erode-app/erode/commit/07365053b613db7ec9ff044c39fe4f75cf8e5d6d))
* **core:** use Structurizr DSL identifiers for element ids and patches ([#411](https://github.com/erode-app/erode/issues/411)) ([c146db1](https://github.com/erode-app/erode/commit/c146db15c678ab5582e541c706d0b6d8d8437593))


### Build System

* **deps-dev:** bump es-toolkit from 1.52.0 to 1.54.0 ([#433](https://github.com/erode-app/erode/issues/433)) ([96e34d2](https://github.com/erode-app/erode/commit/96e34d28355c8b55741fb083f7dd743cef6ec280))
* **deps-dev:** bump markdownlint-cli2 from 0.24.0 to 0.24.1 ([#415](https://github.com/erode-app/erode/issues/415)) ([7b26604](https://github.com/erode-app/erode/commit/7b266040bf8f9f149b7b85504ad463a72e67735d))
* **deps-dev:** bump rimraf from 6.1.3 to 6.1.4 ([#423](https://github.com/erode-app/erode/issues/423)) ([1bd692e](https://github.com/erode-app/erode/commit/1bd692e2e67afa85f40ae2a4af1ec8d59cd3773f))
* **deps:** bump cross-spawn from 7.0.6 to 7.1.2 ([#426](https://github.com/erode-app/erode/issues/426)) ([b047b76](https://github.com/erode-app/erode/commit/b047b76a8b1285b7bd3c480c3450325cd5cd1bd2))
* **deps:** bump fast-xml-parser from 5.12.0 to 5.12.1 ([#430](https://github.com/erode-app/erode/issues/430)) ([d19365f](https://github.com/erode-app/erode/commit/d19365f3fee40ae8978135d99ab4605a8f612be2))
* **deps:** bump http-cache-semantics from 4.2.0 to 4.3.0 ([#434](https://github.com/erode-app/erode/issues/434)) ([3dfb4c1](https://github.com/erode-app/erode/commit/3dfb4c1fa5920d56c4b64e001e77855e0c732ed6))
* **deps:** bump i18next from 26.1.0 to 26.7.2 ([#420](https://github.com/erode-app/erode/issues/420)) ([ed3b0c3](https://github.com/erode-app/erode/commit/ed3b0c36e10fad3c13245eb1f6e765f4c320bcbc))
* **deps:** bump likec4 from 1.59.3 to 1.61.0 ([#401](https://github.com/erode-app/erode/issues/401)) ([bbd84c2](https://github.com/erode-app/erode/commit/bbd84c273d2aa39e4c468568d099a53f9ffd9030))
* **deps:** bump minimatch from 11.0.5 to 11.0.6 ([#384](https://github.com/erode-app/erode/issues/384)) ([6389549](https://github.com/erode-app/erode/commit/6389549090552deb26628c11fbcc63b26d6056e9))
* **deps:** bump minimatch from 11.0.6 to 11.0.8 ([#425](https://github.com/erode-app/erode/issues/425)) ([646a322](https://github.com/erode-app/erode/commit/646a3221c7defe4cf3afa40338b5072fe7caf099))
* **deps:** bump minimatch from 11.0.8 to 11.0.10 ([#436](https://github.com/erode-app/erode/issues/436)) ([c6bcac2](https://github.com/erode-app/erode/commit/c6bcac2482ea6357178964a2740142209956cc8b))
* **deps:** bump parse5, hast-util-from-html and hast-util-raw ([#432](https://github.com/erode-app/erode/issues/432)) ([d4ee108](https://github.com/erode-app/erode/commit/d4ee108407fd453cf7e2519eb926bb427bb6d940))
* **deps:** bump postcss-selector-parser ([#435](https://github.com/erode-app/erode/issues/435)) ([851c19e](https://github.com/erode-app/erode/commit/851c19ebc845c86743cf2409da46ea7d96450077))
* **deps:** bump semver from 7.8.5 to 7.8.6 ([#416](https://github.com/erode-app/erode/issues/416)) ([74c10da](https://github.com/erode-app/erode/commit/74c10dad899d4010697c003aabbfe9c8f12c413b))
* **deps:** bump vite from 8.3.5 to 8.4.5 ([#431](https://github.com/erode-app/erode/issues/431)) ([73ed3d9](https://github.com/erode-app/erode/commit/73ed3d909627d607d5d6c0a88cd23ee32e768d31))
* **deps:** bump ws from 8.21.0 to 8.23.1 ([#427](https://github.com/erode-app/erode/issues/427)) ([97bc38f](https://github.com/erode-app/erode/commit/97bc38ff91695ab96c0f9f7366d74b3a4d64947c))
* require Node.js 26 and pin npm ([#392](https://github.com/erode-app/erode/issues/392)) ([d0a70ec](https://github.com/erode-app/erode/commit/d0a70ec9a1a17ef9e6dd800f2ea9b1395494bfbc))

## [0.11.2](https://github.com/erode-app/erode/compare/0.11.1...0.11.2) (2026-11-11)


### Build System

* **deps-dev:** bump @astrojs/check from 0.9.10 to 0.9.12 ([#375](https://github.com/erode-app/erode/issues/375)) ([3b7bdd6](https://github.com/erode-app/erode/commit/3b7bdd6b7176cf1012d69d28aaadcc90292dfb91))
* **deps-dev:** bump @vitest/coverage-v8 from 5.0.3 to 5.0.5 ([#380](https://github.com/erode-app/erode/issues/380)) ([012fde6](https://github.com/erode-app/erode/commit/012fde62f70630108f7bc462abd177fb0801d3dc))
* **deps-dev:** bump @vitest/coverage-v8 from 5.0.5 to 5.1.0 ([#385](https://github.com/erode-app/erode/issues/385)) ([aaefadd](https://github.com/erode-app/erode/commit/aaefaddcdb6fda3e8e9664b5307d7b856a66e321))
* **deps-dev:** bump eslint from 10.12.0 to 10.14.0 ([#382](https://github.com/erode-app/erode/issues/382)) ([00f34a0](https://github.com/erode-app/erode/commit/00f34a0b91460b798645a738b767949d299669b8))
* **deps-dev:** bump eslint-plugin-astro from 3.1.0 to 3.2.1 ([#373](https://github.com/erode-app/erode/issues/373)) ([a8b1b70](https://github.com/erode-app/erode/commit/a8b1b70f7cae2a3b5a2d588ded2a65dd1f690917))
* **deps:** bump @astrojs/starlight from 0.42.6 to 0.42.7 ([#371](https://github.com/erode-app/erode/issues/371)) ([731a326](https://github.com/erode-app/erode/commit/731a326990f31289fd1ed926f1a913683dc2cc8e))
* **deps:** bump @google/genai from 2.23.0 to 2.31.0 ([#374](https://github.com/erode-app/erode/issues/374)) ([793776d](https://github.com/erode-app/erode/commit/793776dff04d490c6ee644908c8b9e692a686afd))
* **deps:** bump chalk from 6.0.0 to 6.0.1 ([#372](https://github.com/erode-app/erode/issues/372)) ([9a39017](https://github.com/erode-app/erode/commit/9a390173401f7e8ca28f99741dd008cfb26eb115))
* **deps:** bump fast-uri from 3.1.7 to 3.1.9 ([#368](https://github.com/erode-app/erode/issues/368)) ([1d338fb](https://github.com/erode-app/erode/commit/1d338fbc12750e1f6c49bbe29bd970cdf208c0de))
* **deps:** bump fast-xml-parser from 5.7.1 to 5.12.0 ([#390](https://github.com/erode-app/erode/issues/390)) ([8bc928e](https://github.com/erode-app/erode/commit/8bc928e7a6cc82688016ccb78b06bc198b2b3bff))
* **deps:** bump minimatch from 10.2.6 to 11.0.5 ([#386](https://github.com/erode-app/erode/issues/386)) ([02bd1fe](https://github.com/erode-app/erode/commit/02bd1fed956242cf39cb85b6b087dd49ef3cbb96))
* **deps:** bump postcss-selector-parser ([#378](https://github.com/erode-app/erode/issues/378)) ([20b7696](https://github.com/erode-app/erode/commit/20b76966769c30349616378b99146548ffc9a41f))
* **deps:** bump qs from 6.16.0 to 6.17.0 ([#377](https://github.com/erode-app/erode/issues/377)) ([739ce90](https://github.com/erode-app/erode/commit/739ce90e00104fd21420955e75cbd75ee32e41dd))
* **deps:** bump shell-quote and concurrently ([#389](https://github.com/erode-app/erode/issues/389)) ([9e07e4b](https://github.com/erode-app/erode/commit/9e07e4bc418b2fa47c8add673a84545a4031d1cd))
* **deps:** bump undici from 8.11.2 to 8.12.3 ([#369](https://github.com/erode-app/erode/issues/369)) ([690bf87](https://github.com/erode-app/erode/commit/690bf874b95a5971efb4c3403fb3b9e91a020c2f))

## [0.11.1](https://github.com/erode-app/erode/compare/0.11.0...0.11.1) (2026-10-21)


### Build System

* **deps-dev:** bump @commitlint/cli from 21.2.2 to 21.2.4 ([#362](https://github.com/erode-app/erode/issues/362)) ([c9cb564](https://github.com/erode-app/erode/commit/c9cb564674cde6414aa2c34eef1f715a1cfcfb99))
* **deps-dev:** bump @commitlint/config-conventional from 21.2.2 to 21.2.3 ([#340](https://github.com/erode-app/erode/issues/340)) ([266c758](https://github.com/erode-app/erode/commit/266c75824ac1c1afcbcd70c8a4b1b1a9e5a8e3c6))
* **deps-dev:** bump @types/node from 24.13.6 to 24.19.1 ([#347](https://github.com/erode-app/erode/issues/347)) ([6cb5ec3](https://github.com/erode-app/erode/commit/6cb5ec35266cdb3480a1e4dd997b52b0d0197771))
* **deps-dev:** bump @types/node from 24.19.1 to 24.19.2 ([#357](https://github.com/erode-app/erode/issues/357)) ([7baa493](https://github.com/erode-app/erode/commit/7baa4936861a0a85541a34d739992817d4423759))
* **deps-dev:** bump eslint from 10.11.0 to 10.12.0 ([#345](https://github.com/erode-app/erode/issues/345)) ([9db7c24](https://github.com/erode-app/erode/commit/9db7c24ad8d3d0f5e13e3e7ad11fd45b36abb32f))
* **deps-dev:** bump knip from 6.34.0 to 6.38.0 ([#342](https://github.com/erode-app/erode/issues/342)) ([3654e89](https://github.com/erode-app/erode/commit/3654e892843de87d6d63096e0ab22a3411af4bb1))
* **deps-dev:** bump markdownlint-cli2 from 0.23.2 to 0.23.3 ([#339](https://github.com/erode-app/erode/issues/339)) ([9962d13](https://github.com/erode-app/erode/commit/9962d1396fa082a9709519fd2241175d04c48457))
* **deps-dev:** bump prettier from 3.9.6 to 3.9.10 ([#358](https://github.com/erode-app/erode/issues/358)) ([d5d8be9](https://github.com/erode-app/erode/commit/d5d8be955a1963281bae65575c9628d2da7ebe50))
* **deps-dev:** bump tsx from 4.23.13 to 4.23.15 ([#337](https://github.com/erode-app/erode/issues/337)) ([896a696](https://github.com/erode-app/erode/commit/896a6966ab2c37d569d0291ec0cc21fbb020dce3))
* **deps-dev:** bump vitest from 5.0.1 to 5.0.3 ([#349](https://github.com/erode-app/erode/issues/349)) ([c491d80](https://github.com/erode-app/erode/commit/c491d80655c46f3e247d31044510602bb344b011))
* **deps-dev:** bump vitest from 5.0.3 to 5.0.5 ([#364](https://github.com/erode-app/erode/issues/364)) ([c7c2888](https://github.com/erode-app/erode/commit/c7c288848eeb0f349a0759bc755296084969a328))
* **deps:** bump @astrojs/starlight from 0.42.2 to 0.42.6 ([#365](https://github.com/erode-app/erode/issues/365)) ([abacabc](https://github.com/erode-app/erode/commit/abacabc41360daa0ca18ca69594cb7b04c8a058f))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.63.2 to 4.63.5 ([#338](https://github.com/erode-app/erode/issues/338)) ([0ce90e7](https://github.com/erode-app/erode/commit/0ce90e7525acd7bf2db887c97936b6a5e3785a50))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.63.5 to 4.64.9 ([#355](https://github.com/erode-app/erode/issues/355)) ([fe44cf4](https://github.com/erode-app/erode/commit/fe44cf4ccb32df64993d45273f198f90761ed25e))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.64.9 to 4.64.10 ([#363](https://github.com/erode-app/erode/issues/363)) ([691ad4c](https://github.com/erode-app/erode/commit/691ad4c2a467b123c0eb768dc74c2a769a4da188))
* **deps:** bump brace-expansion from 5.0.9 to 5.0.12 ([#343](https://github.com/erode-app/erode/issues/343)) ([4bedee9](https://github.com/erode-app/erode/commit/4bedee9cd7d5c4b0b01a14d306e78ac03f1973cf))
* **deps:** bump devalue from 5.9.2 to 5.9.4 ([#351](https://github.com/erode-app/erode/issues/351)) ([47d028d](https://github.com/erode-app/erode/commit/47d028d29c3d559c129ee1bceabd23de4590c1e1))
* **deps:** bump markdown-it and markdownlint-cli2 ([#360](https://github.com/erode-app/erode/issues/360)) ([b1e84e3](https://github.com/erode-app/erode/commit/b1e84e36e6f27a653e936833404ba918fd418f2f))
* **deps:** bump openai from 7.15.0 to 7.38.0 ([#366](https://github.com/erode-app/erode/issues/366)) ([e745497](https://github.com/erode-app/erode/commit/e74549729ad7ac92f229fdd02c284d5285916cc2))
* **deps:** bump protobufjs from 7.5.8 to 7.6.6 ([#336](https://github.com/erode-app/erode/issues/336)) ([9066fd9](https://github.com/erode-app/erode/commit/9066fd96ed85d2ddb1cc3e0a15f94ca631b63a9a))
* **deps:** bump sharp from 0.35.4 to 0.35.5 ([#353](https://github.com/erode-app/erode/issues/353)) ([99e504f](https://github.com/erode-app/erode/commit/99e504f7adbe13b3017c5645fef24d68f98974fe))
* **deps:** bump source-map-js from 1.2.1 to 1.2.2 ([#352](https://github.com/erode-app/erode/issues/352)) ([66af171](https://github.com/erode-app/erode/commit/66af1711e17c40640a74ee360ef60f82ca7fde87))
* **deps:** bump starlight-blog from 0.29.0 to 0.30.0 ([#348](https://github.com/erode-app/erode/issues/348)) ([5fe80b6](https://github.com/erode-app/erode/commit/5fe80b6c6c8a794b129981e8cb615787c79adafc))
* **deps:** bump starlight-links-validator from 0.26.0 to 0.27.0 ([#354](https://github.com/erode-app/erode/issues/354)) ([a2dc703](https://github.com/erode-app/erode/commit/a2dc7034f43e33c6745d90d8c34aef37faef607d))
* **deps:** bump undici from 8.10.0 to 8.11.2 ([#334](https://github.com/erode-app/erode/issues/334)) ([82b24c2](https://github.com/erode-app/erode/commit/82b24c2532957d99463362486167f0d0f6dd9daa))
* **deps:** bump vite from 8.2.2 to 8.3.5 ([#361](https://github.com/erode-app/erode/issues/361)) ([f1c8c30](https://github.com/erode-app/erode/commit/f1c8c30659cff21f19747f407926a0033454fbac))
* **deps:** bump zod from 4.5.4 to 4.6.7 ([#359](https://github.com/erode-app/erode/issues/359)) ([2ff2582](https://github.com/erode-app/erode/commit/2ff2582a14ca00a35b42a2be8f17fdcdea811384))

## [0.11.0](https://github.com/erode-app/erode/compare/0.10.3...0.11.0) (2026-09-24)


### Features

* **core:** recognize Azure DevOps repository URLs ([#333](https://github.com/erode-app/erode/issues/333)) ([576b269](https://github.com/erode-app/erode/commit/576b269a5aa922544a63d25ed8ace3d1914b1751))


### Build System

* **deps-dev:** bump @types/node from 24.13.3 to 24.13.4 ([#324](https://github.com/erode-app/erode/issues/324)) ([69d66e1](https://github.com/erode-app/erode/commit/69d66e181b5e92aeee45236d6b472caf68f64220))
* **deps-dev:** bump @types/node from 24.13.4 to 24.13.6 ([#330](https://github.com/erode-app/erode/issues/330)) ([80e75ca](https://github.com/erode-app/erode/commit/80e75ca95a7b41170212b8934dd4ce62d8396c2b))
* **deps-dev:** bump eslint from 10.10.0 to 10.11.0 ([#332](https://github.com/erode-app/erode/issues/332)) ([2d6e2e1](https://github.com/erode-app/erode/commit/2d6e2e1b301a57779746e8df78ceb492e38b19fc))
* **deps-dev:** bump eslint from 10.8.1 to 10.10.0 ([#317](https://github.com/erode-app/erode/issues/317)) ([8d7ab74](https://github.com/erode-app/erode/commit/8d7ab74e33c12c01dbae1c5fb12bbd287f36b0b3))
* **deps-dev:** bump vitest from 4.1.11 to 5.0.0 ([#316](https://github.com/erode-app/erode/issues/316)) ([6f3c44d](https://github.com/erode-app/erode/commit/6f3c44d41fc848426020d63778de0d95feb87aa9))
* **deps-dev:** bump vitest from 5.0.0 to 5.0.1 ([#329](https://github.com/erode-app/erode/issues/329)) ([1388652](https://github.com/erode-app/erode/commit/1388652bbbdda796ae920ead9a6f18d8c6646891))
* **deps:** bump @anthropic-ai/sdk from 0.122.0 to 0.124.0 ([#318](https://github.com/erode-app/erode/issues/318)) ([a35eef4](https://github.com/erode-app/erode/commit/a35eef4a8634009bda316b2c8ac3e0b5a9ddc0fb))
* **deps:** bump @anthropic-ai/sdk from 0.124.0 to 0.125.0 ([#323](https://github.com/erode-app/erode/issues/323)) ([981d0fc](https://github.com/erode-app/erode/commit/981d0fce9655b8f1e4522921f0f927fbbedd57f4))
* **deps:** bump @astrojs/starlight from 0.42.0 to 0.42.2 ([#331](https://github.com/erode-app/erode/issues/331)) ([ae6c837](https://github.com/erode-app/erode/commit/ae6c8371cd3ea84f909b46766308d6fb27400f26))
* **deps:** bump @google/genai from 2.21.0 to 2.23.0 ([#327](https://github.com/erode-app/erode/issues/327)) ([afb26dc](https://github.com/erode-app/erode/commit/afb26dc5771ce83822c2c1232dace5c797af078f))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.63.1 to 4.63.2 ([#322](https://github.com/erode-app/erode/issues/322)) ([473650b](https://github.com/erode-app/erode/commit/473650b4ebee8bdd2d7445cffa562f44357a9f69))
* **deps:** bump astro from 7.3.2 to 7.3.3 ([#328](https://github.com/erode-app/erode/issues/328)) ([e06cf84](https://github.com/erode-app/erode/commit/e06cf8459928f4f16a70de0d239efe8a7e4bc7a1))
* **deps:** bump devalue from 5.8.1 to 5.9.2 ([#326](https://github.com/erode-app/erode/issues/326)) ([475c616](https://github.com/erode-app/erode/commit/475c616710b9ad934080f9dcbc9eb8cea00974a9))
* **deps:** bump openai from 7.10.0 to 7.15.0 ([#325](https://github.com/erode-app/erode/issues/325)) ([9e0a164](https://github.com/erode-app/erode/commit/9e0a164c8033122d91f1acc3b1f8df230677e32a))
* **deps:** bump typescript-eslint from 8.69.0 to 8.70.0 ([#321](https://github.com/erode-app/erode/issues/321)) ([07b65fb](https://github.com/erode-app/erode/commit/07b65fb6dcd1583c270d3a4b1f9b34ec6eed2a92))

## [0.10.3](https://github.com/erode-app/erode/compare/0.10.2...0.10.3) (2026-09-10)


### Build System

* **deps-dev:** bump @vitest/coverage-v8 from 4.1.11 to 5.0.0 ([#306](https://github.com/erode-app/erode/issues/306)) ([9e90a1b](https://github.com/erode-app/erode/commit/9e90a1bd047a0053a8d71b0198485d06a3b3c5cc))
* **deps-dev:** bump js-yaml from 4.3.1 to 4.3.2 ([#311](https://github.com/erode-app/erode/issues/311)) ([dc0630e](https://github.com/erode-app/erode/commit/dc0630e49191d36080f3489b9180b0871fb75174))
* **deps-dev:** bump knip from 6.31.0 to 6.34.0 ([#312](https://github.com/erode-app/erode/issues/312)) ([2311349](https://github.com/erode-app/erode/commit/2311349bebe14969bec1e0f913b6ce3710eb07a6))
* **deps-dev:** bump tsx from 4.23.11 to 4.23.13 ([#315](https://github.com/erode-app/erode/issues/315)) ([f6939bc](https://github.com/erode-app/erode/commit/f6939bcf8d8f702ad21b2834a616f1e9a33ca13c))
* **deps:** bump @astrojs/starlight from 0.41.7 to 0.42.0 ([#303](https://github.com/erode-app/erode/issues/303)) ([fbffaf3](https://github.com/erode-app/erode/commit/fbffaf39ff258cd2bf561278c697774c30a5931b))
* **deps:** bump @google/genai from 2.19.0 to 2.21.0 ([#314](https://github.com/erode-app/erode/issues/314)) ([d40c341](https://github.com/erode-app/erode/commit/d40c341e8d524c8bee7b48529a87d1054a8454b3))
* **deps:** bump astro from 7.2.2 to 7.3.2 ([#310](https://github.com/erode-app/erode/issues/310)) ([39c3f2f](https://github.com/erode-app/erode/commit/39c3f2f3bf4d58df1a29d9e83955858c46fe32ff))
* **deps:** bump likec4 from 1.59.2 to 1.59.3 ([#307](https://github.com/erode-app/erode/issues/307)) ([adda2ac](https://github.com/erode-app/erode/commit/adda2acd564856f3e4d2978dbdc798671439840e))
* **deps:** bump openai from 7.8.0 to 7.10.0 ([#305](https://github.com/erode-app/erode/issues/305)) ([61ee71c](https://github.com/erode-app/erode/commit/61ee71cea13ccd0756fb0635986a1bb3f3b20d36))
* **deps:** bump starlight-links-validator from 0.25.3 to 0.26.0 ([#304](https://github.com/erode-app/erode/issues/304)) ([d53b2ca](https://github.com/erode-app/erode/commit/d53b2ca0a5f0659324dd0b515c5b1994329a8670))
* **deps:** bump svgo from 4.0.2 to 4.1.0 ([#309](https://github.com/erode-app/erode/issues/309)) ([8246560](https://github.com/erode-app/erode/commit/82465608e49b25835943fd81e4edac517273ffad))
* **deps:** bump typescript-eslint from 8.66.0 to 8.69.0 ([#313](https://github.com/erode-app/erode/issues/313)) ([d334f03](https://github.com/erode-app/erode/commit/d334f03c516c88b2a7aad3783f4844cc8f29ebd1))

## [0.10.2](https://github.com/erode-app/erode/compare/0.10.1...0.10.2) (2026-09-02)


### Build System

* **deps-dev:** bump @vitest/coverage-v8 from 4.1.10 to 4.1.11 ([#289](https://github.com/erode-app/erode/issues/289)) ([e49df86](https://github.com/erode-app/erode/commit/e49df8663732ba8c55fd75399ca5dfe990cf4c0a))
* **deps:** bump @anthropic-ai/sdk from 0.117.1 to 0.120.0 ([#291](https://github.com/erode-app/erode/issues/291)) ([ccc1e8d](https://github.com/erode-app/erode/commit/ccc1e8d8b58bfaa31096f12d9b8c50ebd5c28699))
* **deps:** bump @anthropic-ai/sdk from 0.120.0 to 0.122.0 ([#296](https://github.com/erode-app/erode/issues/296)) ([6db5e65](https://github.com/erode-app/erode/commit/6db5e65f9a03ab79d8a5bcff24119e3e0945f64a))
* **deps:** bump @google/genai from 2.16.0 to 2.19.0 ([#295](https://github.com/erode-app/erode/issues/295)) ([2ab1b6b](https://github.com/erode-app/erode/commit/2ab1b6b555ccc0c1826f7af5961575a262f01d2f))
* **deps:** bump @humanfs/node from 0.16.7 to 0.16.8 ([#301](https://github.com/erode-app/erode/issues/301)) ([7f1f739](https://github.com/erode-app/erode/commit/7f1f73923b98b7eb104da7e2c248e05a54bfa428))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.62.4 to 4.62.5 ([#290](https://github.com/erode-app/erode/issues/290)) ([153ff75](https://github.com/erode-app/erode/commit/153ff75448990e33d0c64020d9e1eb8bd8493beb))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.62.5 to 4.63.1 ([#297](https://github.com/erode-app/erode/issues/297)) ([a005185](https://github.com/erode-app/erode/commit/a0051853082abfab16257e34a8b777e0c0ba81fc))
* **deps:** bump astro from 7.2.2 to 7.2.4 ([#292](https://github.com/erode-app/erode/issues/292)) ([6a29ffb](https://github.com/erode-app/erode/commit/6a29ffbdb90fc0f47729e707567b9cd66312ea55))
* **deps:** bump fast-uri from 3.1.5 to 3.1.7 ([#300](https://github.com/erode-app/erode/issues/300)) ([16e88a0](https://github.com/erode-app/erode/commit/16e88a0d8a17c7791e2e3f15a6f1c3a2b7b3bf81))
* **deps:** bump openai from 7.4.0 to 7.5.0 ([#288](https://github.com/erode-app/erode/issues/288)) ([cd855f3](https://github.com/erode-app/erode/commit/cd855f314086915041dfcb456c2b668c1b7a51c4))
* **deps:** bump openai from 7.5.0 to 7.8.0 ([#298](https://github.com/erode-app/erode/issues/298)) ([3137377](https://github.com/erode-app/erode/commit/3137377b0254667dfd03c5f7746fe09cff966d8e))
* **deps:** bump qs from 6.15.2 to 6.16.0 ([#302](https://github.com/erode-app/erode/issues/302)) ([96b9724](https://github.com/erode-app/erode/commit/96b97240ce8c05f7c936c71eda8d9ac34ef746c6))
* **deps:** bump sharp from 0.34.5 to 0.35.4 ([#293](https://github.com/erode-app/erode/issues/293)) ([8cd003c](https://github.com/erode-app/erode/commit/8cd003c5a4a38720bd21311dfa0af13dd754dcc6))
* **deps:** bump starlight-blog from 0.28.0 to 0.29.0 ([#299](https://github.com/erode-app/erode/issues/299)) ([e22df17](https://github.com/erode-app/erode/commit/e22df17df5e0dd1056b00c1dfd497b4425d4e7f0))

## [0.10.1](https://github.com/erode-app/erode/compare/0.10.0...0.10.1) (2026-08-19)


### Build System

* **deps-dev:** bump @commitlint/cli from 21.2.1 to 21.2.2 ([#285](https://github.com/erode-app/erode/issues/285)) ([7f7d6f0](https://github.com/erode-app/erode/commit/7f7d6f098413eddf0fea928b134aa861baeb3504))
* **deps-dev:** bump concurrently from 10.0.4 to 10.0.5 ([#286](https://github.com/erode-app/erode/issues/286)) ([b789550](https://github.com/erode-app/erode/commit/b789550d6687d52c60b99baa398108ce7896adef))
* **deps-dev:** bump eslint from 10.8.0 to 10.8.1 ([#277](https://github.com/erode-app/erode/issues/277)) ([cf51335](https://github.com/erode-app/erode/commit/cf513358bc29dc191d2c69e514e50dc52f80f2bc))
* **deps-dev:** bump tsx from 4.23.6 to 4.23.11 ([#278](https://github.com/erode-app/erode/issues/278)) ([bfca2f0](https://github.com/erode-app/erode/commit/bfca2f018002d3927bd6ca9c41ed2364a7f4897b))
* **deps:** bump @anthropic-ai/sdk from 0.115.0 to 0.116.0 ([#281](https://github.com/erode-app/erode/issues/281)) ([4fd9cb6](https://github.com/erode-app/erode/commit/4fd9cb6059d28d4cc9aef244f70b0c05b6e360e1))
* **deps:** bump @anthropic-ai/sdk from 0.116.0 to 0.117.1 ([#283](https://github.com/erode-app/erode/issues/283)) ([162366a](https://github.com/erode-app/erode/commit/162366a9d7729cd8be1da76906386b81e26915d5))
* **deps:** bump @google/genai from 2.15.0 to 2.16.0 ([#280](https://github.com/erode-app/erode/issues/280)) ([4eb289f](https://github.com/erode-app/erode/commit/4eb289f2df28186299e36b303a8a6abf0bdf3ba3))
* **deps:** bump astro from 7.1.6 to 7.2.0 ([#279](https://github.com/erode-app/erode/issues/279)) ([06caf39](https://github.com/erode-app/erode/commit/06caf392d53cf82c74da6ffdb0e6699dfc6457b5))
* **deps:** bump astro from 7.2.0 to 7.2.2 ([#284](https://github.com/erode-app/erode/issues/284)) ([da0de8f](https://github.com/erode-app/erode/commit/da0de8fb7d107d7d37c9450dc679718060b6917a))
* **deps:** bump starlight-links-validator from 0.25.2 to 0.25.3 ([#287](https://github.com/erode-app/erode/issues/287)) ([cfdad94](https://github.com/erode-app/erode/commit/cfdad9488aed2dabbde340a4c8bc6835c78622e9))

## [0.10.0](https://github.com/erode-app/erode/compare/0.9.5...0.10.0) (2026-08-09)


### Features

* update default AI models ([#276](https://github.com/erode-app/erode/issues/276)) ([203ee9a](https://github.com/erode-app/erode/commit/203ee9a78ea65f2d28e95221677e8d1199fe7a60))


### Build System

* **deps-dev:** bump @astrojs/check from 0.9.9 to 0.9.10 ([#265](https://github.com/erode-app/erode/issues/265)) ([ecc26d0](https://github.com/erode-app/erode/commit/ecc26d092b856e2fa32cde2b80d80e8c0b634511))
* **deps-dev:** bump @commitlint/cli from 21.0.2 to 21.2.0 ([#234](https://github.com/erode-app/erode/issues/234)) ([798693c](https://github.com/erode-app/erode/commit/798693c5dda88919b40d809e7847037c27af67ab))
* **deps-dev:** bump @commitlint/cli from 21.2.0 to 21.2.1 ([#258](https://github.com/erode-app/erode/issues/258)) ([6546c3a](https://github.com/erode-app/erode/commit/6546c3a3622bd205c320d466e5d4a633e926ffdf))
* **deps-dev:** bump @commitlint/config-conventional from 21.0.2 to 21.1.0 ([#230](https://github.com/erode-app/erode/issues/230)) ([9ea7f0f](https://github.com/erode-app/erode/commit/9ea7f0f0edf8eb171e22534f2d0cd36dda2309ae))
* **deps-dev:** bump @types/node from 24.12.4 to 24.13.2 ([#217](https://github.com/erode-app/erode/issues/217)) ([720bebd](https://github.com/erode-app/erode/commit/720bebd0432740ad32f9d1e49366e6f28a26cf7e))
* **deps-dev:** bump @types/node from 24.13.2 to 24.13.3 ([#261](https://github.com/erode-app/erode/issues/261)) ([aad8e23](https://github.com/erode-app/erode/commit/aad8e23a6ad2a3ffe5d035fffca21e7b008f6526))
* **deps-dev:** bump @vitest/coverage-v8 from 4.1.7 to 4.1.9 ([#229](https://github.com/erode-app/erode/issues/229)) ([623eeb2](https://github.com/erode-app/erode/commit/623eeb241d1f41796352251f9af29e27fda0d197))
* **deps-dev:** bump concurrently from 10.0.3 to 10.0.4 ([#273](https://github.com/erode-app/erode/issues/273)) ([8a62996](https://github.com/erode-app/erode/commit/8a629967742b3a264498c7e96e739e16895c7cb2))
* **deps-dev:** bump eslint from 10.4.1 to 10.5.0 ([#220](https://github.com/erode-app/erode/issues/220)) ([d6fbd3e](https://github.com/erode-app/erode/commit/d6fbd3e73523f37278b28a48755b692c74d48c91))
* **deps-dev:** bump eslint from 10.5.0 to 10.8.0 ([#268](https://github.com/erode-app/erode/issues/268)) ([96704d7](https://github.com/erode-app/erode/commit/96704d7e1b81c3700c720d6f67013339a7e82800))
* **deps-dev:** bump eslint-plugin-astro from 1.7.0 to 3.1.0 ([#249](https://github.com/erode-app/erode/issues/249)) ([7050017](https://github.com/erode-app/erode/commit/705001720a34aa6b4701f2e03ad7a37596d10f7c))
* **deps-dev:** bump knip from 6.14.1 to 6.20.0 ([#227](https://github.com/erode-app/erode/issues/227)) ([24f0f60](https://github.com/erode-app/erode/commit/24f0f60359687b0a7edff1e30a1ae592421535ca))
* **deps-dev:** bump knip from 6.20.0 to 6.31.0 ([#262](https://github.com/erode-app/erode/issues/262)) ([11e3db4](https://github.com/erode-app/erode/commit/11e3db4d75648e47ec57581288ed4fcea0042559))
* **deps-dev:** bump markdownlint-cli2 from 0.23.1 to 0.23.2 ([#266](https://github.com/erode-app/erode/issues/266)) ([0a973b8](https://github.com/erode-app/erode/commit/0a973b81b48bb249272f95edfe35db2dc9042921))
* **deps-dev:** bump prettier from 3.8.3 to 3.9.6 ([#271](https://github.com/erode-app/erode/issues/271)) ([d007c81](https://github.com/erode-app/erode/commit/d007c8176f6ba4dfc51eb7367dfeb72f332427c7))
* **deps-dev:** bump tsx from 4.22.4 to 4.23.5 ([#270](https://github.com/erode-app/erode/issues/270)) ([92a4855](https://github.com/erode-app/erode/commit/92a4855d02348e370248512c862592929eabd726))
* **deps-dev:** bump tsx from 4.23.5 to 4.23.6 ([#275](https://github.com/erode-app/erode/issues/275)) ([2b04848](https://github.com/erode-app/erode/commit/2b048484bc50e97bfa5611746aebcda2812522a2))
* **deps-dev:** bump typescript from 6.0.3 to 7.0.2 ([#267](https://github.com/erode-app/erode/issues/267)) ([349fc41](https://github.com/erode-app/erode/commit/349fc418c2f71b3761b8d7f32b10e94a2d7d8fc5))
* **deps-dev:** bump vitest from 4.1.7 to 4.1.9 ([#221](https://github.com/erode-app/erode/issues/221)) ([97f034c](https://github.com/erode-app/erode/commit/97f034cc09575aba75183ed20ce4398b0977512e))
* **deps-dev:** bump vitest from 4.1.9 to 4.1.10 ([#239](https://github.com/erode-app/erode/issues/239)) ([ab05bcb](https://github.com/erode-app/erode/commit/ab05bcb6526f00ef93e56ff29914aa10bd9ba45e))
* **deps:** bump @anthropic-ai/sdk from 0.100.1 to 0.104.2 ([#219](https://github.com/erode-app/erode/issues/219)) ([e076a63](https://github.com/erode-app/erode/commit/e076a6302f17e0ab33333a9149be9b8e49ec3d20))
* **deps:** bump @anthropic-ai/sdk from 0.104.2 to 0.110.0 ([#237](https://github.com/erode-app/erode/issues/237)) ([470cd23](https://github.com/erode-app/erode/commit/470cd23d77669eb9d9c53d8d14f8a51dfebb098c))
* **deps:** bump @anthropic-ai/sdk from 0.110.0 to 0.115.0 ([#272](https://github.com/erode-app/erode/issues/272)) ([ce290e8](https://github.com/erode-app/erode/commit/ce290e8f649d8a19cc71fe74240297d3795b7b8c))
* **deps:** bump @astrojs/rss from 4.0.18 to 4.0.19 ([#243](https://github.com/erode-app/erode/issues/243)) ([98af34f](https://github.com/erode-app/erode/commit/98af34f0eb512900aa16162f7297746621f4cf36))
* **deps:** bump @google/genai from 2.8.0 to 2.15.0 ([#269](https://github.com/erode-app/erode/issues/269)) ([b879c13](https://github.com/erode-app/erode/commit/b879c136d30afd210d08859eb3aad1f4869245dd))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.60.4 to 4.62.4 ([#257](https://github.com/erode-app/erode/issues/257)) ([9fd8ec5](https://github.com/erode-app/erode/commit/9fd8ec52d223825ded5434da2a40dc5f41595baf))
* **deps:** bump astro from 6.3.8 to 7.1.6 ([#247](https://github.com/erode-app/erode/issues/247)) ([beeef8d](https://github.com/erode-app/erode/commit/beeef8d69c42b5d1458b6b1a2926b2bb3246e283))
* **deps:** bump brace-expansion and gaxios ([#244](https://github.com/erode-app/erode/issues/244)) ([df0f47b](https://github.com/erode-app/erode/commit/df0f47b88be6f3cc6abdf8ce0298dd084ec15a59))
* **deps:** bump brace-expansion from 5.0.7 to 5.0.9 ([#252](https://github.com/erode-app/erode/issues/252)) ([8b2c691](https://github.com/erode-app/erode/commit/8b2c69133bd8416ad1d25a84f8fee9f55a1cb487))
* **deps:** bump chalk from 5.6.2 to 6.0.0 ([#274](https://github.com/erode-app/erode/issues/274)) ([a359e76](https://github.com/erode-app/erode/commit/a359e7686e14075f04a41c32058e8ec780f687a0))
* **deps:** bump commander from 14.0.3 to 15.0.0 ([#263](https://github.com/erode-app/erode/issues/263)) ([8f662b7](https://github.com/erode-app/erode/commit/8f662b79e3dba5b02d61b5d8306111dff89b12dc))
* **deps:** bump eslint-plugin-check-file from 3.3.1 to 3.3.2 ([#264](https://github.com/erode-app/erode/issues/264)) ([c29ee2d](https://github.com/erode-app/erode/commit/c29ee2d10ff6ad8e77cac34524985014ae4baee8))
* **deps:** bump fast-uri from 3.1.2 to 3.1.4 ([#250](https://github.com/erode-app/erode/issues/250)) ([ff6389d](https://github.com/erode-app/erode/commit/ff6389d3c4242963f9f5ebffed18b2bdc6587370))
* **deps:** bump fast-uri from 3.1.4 to 3.1.5 ([#253](https://github.com/erode-app/erode/issues/253)) ([937196b](https://github.com/erode-app/erode/commit/937196b1f423fc84ce9d33667e25619c2338621d))
* **deps:** bump likec4 from 1.57.0 to 1.59.1 ([#248](https://github.com/erode-app/erode/issues/248)) ([44e77a7](https://github.com/erode-app/erode/commit/44e77a728bc74fb4ded8bc2f34d9dfae9aba0764))
* **deps:** bump likec4 from 1.59.1 to 1.59.2 ([#259](https://github.com/erode-app/erode/issues/259)) ([6d1aafb](https://github.com/erode-app/erode/commit/6d1aafb627239c3e46cededba805cf888df3007e))
* **deps:** bump markdown-it and markdownlint-cli2 ([#242](https://github.com/erode-app/erode/issues/242)) ([f37b197](https://github.com/erode-app/erode/commit/f37b1977a5d4019ac3c20da5e73a3d16c4146ffe))
* **deps:** bump minimatch from 10.2.5 to 10.2.6 ([#256](https://github.com/erode-app/erode/issues/256)) ([78c8ed9](https://github.com/erode-app/erode/commit/78c8ed9d72774ec9f6005c40b30ee9d3f9d7fdb8))
* **deps:** bump openai from 6.42.0 to 7.4.0 ([#260](https://github.com/erode-app/erode/issues/260)) ([ee9bd08](https://github.com/erode-app/erode/commit/ee9bd086a8a3426b01e8c878f56320011c5fd8e5))
* **deps:** bump postcss from 8.5.22 to 8.5.25 ([#254](https://github.com/erode-app/erode/issues/254)) ([74a83ab](https://github.com/erode-app/erode/commit/74a83abb3e6843551fe4ad666d3e373cc0f98021))
* **deps:** bump starlight-links-validator from 0.24.0 to 0.24.1 ([#216](https://github.com/erode-app/erode/issues/216)) ([c281321](https://github.com/erode-app/erode/commit/c2813218e6c1ddbd573521e20d3a43989bf12f28))
* **deps:** bump svgo from 4.0.1 to 4.0.2 ([#251](https://github.com/erode-app/erode/issues/251)) ([bce8eb3](https://github.com/erode-app/erode/commit/bce8eb3bb63ec1af77bc4ba13c98d594339f5e03))
* **deps:** bump vite from 7.3.2 to 8.2.1 ([#255](https://github.com/erode-app/erode/issues/255)) ([95ab3c2](https://github.com/erode-app/erode/commit/95ab3c2c33f8cf8f32ddedab72119f855b6b2c98))
* **deps:** bump ws from 8.20.1 to 8.21.0 ([#223](https://github.com/erode-app/erode/issues/223)) ([91ee9b3](https://github.com/erode-app/erode/commit/91ee9b3a881ae99615e3d77cb7a8bd0813f269a4))

## [0.9.5](https://github.com/erode-app/erode/compare/0.9.4...0.9.5) (2026-06-15)


### Build System

* **deps-dev:** bump @commitlint/cli from 20.5.3 to 21.0.2 ([#208](https://github.com/erode-app/erode/issues/208)) ([7438b4a](https://github.com/erode-app/erode/commit/7438b4a37dbd5ed3777a0c7711c4867360330420))
* **deps-dev:** bump @commitlint/config-conventional from 20.5.3 to 21.0.2 ([#206](https://github.com/erode-app/erode/issues/206)) ([23c4b1f](https://github.com/erode-app/erode/commit/23c4b1f16e91837cc42d07aba2b0cad84fe325e6))
* **deps-dev:** bump @types/node from 24.12.2 to 24.12.4 ([#210](https://github.com/erode-app/erode/issues/210)) ([feffa53](https://github.com/erode-app/erode/commit/feffa5321c362314173d56b5bc70eeda36a230a7))
* **deps-dev:** bump @vitest/coverage-v8 from 4.1.5 to 4.1.6 ([#186](https://github.com/erode-app/erode/issues/186)) ([e773ea4](https://github.com/erode-app/erode/commit/e773ea40b0c7fb4eed83f3a2c8f3de7d8022288b))
* **deps-dev:** bump eslint from 10.3.0 to 10.4.1 ([#213](https://github.com/erode-app/erode/issues/213)) ([db88df7](https://github.com/erode-app/erode/commit/db88df77c2064805d66f39d53cd76c28b84e1a06))
* **deps-dev:** bump knip from 6.12.0 to 6.14.1 ([#196](https://github.com/erode-app/erode/issues/196)) ([3dd06b9](https://github.com/erode-app/erode/commit/3dd06b9295d8f8ca641b8fe3b77be6ec2fe18f20))
* **deps-dev:** bump tsx from 4.21.0 to 4.22.4 ([#209](https://github.com/erode-app/erode/issues/209)) ([160b1ac](https://github.com/erode-app/erode/commit/160b1ac3b0989ed485fd618e680f5d02e0a8312d))
* **deps-dev:** bump vitest from 4.1.5 to 4.1.6 ([#183](https://github.com/erode-app/erode/issues/183)) ([543162c](https://github.com/erode-app/erode/commit/543162c7ae6b277940cf0f8ad7afca00abf1d973))
* **deps-dev:** bump vitest from 4.1.6 to 4.1.7 ([#197](https://github.com/erode-app/erode/issues/197)) ([bf25e54](https://github.com/erode-app/erode/commit/bf25e5491bc74ee4797f692c03ff53bb1bc3c0d2))
* **deps:** bump @anthropic-ai/sdk from 0.95.0 to 0.96.0 ([#188](https://github.com/erode-app/erode/issues/188)) ([21a9b12](https://github.com/erode-app/erode/commit/21a9b12b455961ba67d563b60621db6497c29656))
* **deps:** bump @anthropic-ai/sdk from 0.96.0 to 0.100.1 ([#207](https://github.com/erode-app/erode/issues/207)) ([f73def0](https://github.com/erode-app/erode/commit/f73def0f65bc838500c5201620a32f8f0fdda0fd))
* **deps:** bump @astrojs/starlight from 0.38.4 to 0.39.2 ([#187](https://github.com/erode-app/erode/issues/187)) ([399643b](https://github.com/erode-app/erode/commit/399643bfdc4bdeaac44945d6ea654c920eaaaafd))
* **deps:** bump @google/genai from 1.52.0 to 2.8.0 ([#211](https://github.com/erode-app/erode/issues/211)) ([06d647e](https://github.com/erode-app/erode/commit/06d647e1848f310d9c6d8ccb0add8db8dce16bde))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.60.2 to 4.60.3 ([#185](https://github.com/erode-app/erode/issues/185)) ([daa3cc8](https://github.com/erode-app/erode/commit/daa3cc80dbbd2962579457a9ea1d1cbacc0c25ec))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.60.3 to 4.60.4 ([#201](https://github.com/erode-app/erode/issues/201)) ([7df40f4](https://github.com/erode-app/erode/commit/7df40f48313667791bc19beaeafa7e2b42588511))
* **deps:** bump astro from 6.2.2 to 6.3.6 ([#198](https://github.com/erode-app/erode/issues/198)) ([dca07ca](https://github.com/erode-app/erode/commit/dca07ca849252686f5698b8cdf9ae486b0db85d1))
* **deps:** bump astro from 6.3.6 to 6.3.8 ([#203](https://github.com/erode-app/erode/issues/203)) ([f41fed5](https://github.com/erode-app/erode/commit/f41fed551f44943ecfbdaeac78cdb4d91bc56b5f))
* **deps:** bump brace-expansion from 5.0.5 to 5.0.6 ([#191](https://github.com/erode-app/erode/issues/191)) ([4681fb6](https://github.com/erode-app/erode/commit/4681fb6a092e7ab79d705afebbc976bb67e6c7ff))
* **deps:** bump devalue from 5.6.4 to 5.8.1 ([#190](https://github.com/erode-app/erode/issues/190)) ([fde6bab](https://github.com/erode-app/erode/commit/fde6bab5ad39648b9ea1c1db7a1a5cd0ed8e6642))
* **deps:** bump likec4 from 1.56.0 to 1.57.0 ([#200](https://github.com/erode-app/erode/issues/200)) ([a68bd03](https://github.com/erode-app/erode/commit/a68bd0300c87755c1e25b87bd016d87664805942))
* **deps:** bump node from 24-slim to 26-slim ([#182](https://github.com/erode-app/erode/issues/182)) ([9ccd099](https://github.com/erode-app/erode/commit/9ccd099ed23af339d3b58dbd753a6317ea24f3c8))
* **deps:** bump openai from 6.35.0 to 6.38.0 ([#194](https://github.com/erode-app/erode/issues/194)) ([a5c1ebb](https://github.com/erode-app/erode/commit/a5c1ebb92438197b765fa0c66074450105814989))
* **deps:** bump openai from 6.38.0 to 6.39.0 ([#202](https://github.com/erode-app/erode/issues/202)) ([06523bb](https://github.com/erode-app/erode/commit/06523bb710d7afb8cf7a824e8716dd5004776e72))
* **deps:** bump openai from 6.39.0 to 6.42.0 ([#214](https://github.com/erode-app/erode/issues/214)) ([cab66c2](https://github.com/erode-app/erode/commit/cab66c2e51be8ed132de0931c4adfedd8f4e8f76))
* **deps:** bump qs from 6.15.0 to 6.15.2 ([#199](https://github.com/erode-app/erode/issues/199)) ([4844f23](https://github.com/erode-app/erode/commit/4844f2351679898e991a3f95460e6aaaaa40f004))
* **deps:** bump shell-quote and concurrently ([#215](https://github.com/erode-app/erode/issues/215)) ([12f0190](https://github.com/erode-app/erode/commit/12f019030cd2ddce72486dd35203804b66728428))
* **deps:** bump typescript-eslint from 8.59.1 to 8.59.4 ([#193](https://github.com/erode-app/erode/issues/193)) ([1bf3a72](https://github.com/erode-app/erode/commit/1bf3a7290b3d0510dc5da791b270065f0ffe45c8))
* **deps:** bump typescript-eslint from 8.59.4 to 8.60.0 ([#204](https://github.com/erode-app/erode/issues/204)) ([12765b0](https://github.com/erode-app/erode/commit/12765b00e129f0e814824af24c7a6555396e5d6a))
* **deps:** bump ws from 8.19.0 to 8.20.1 ([#192](https://github.com/erode-app/erode/issues/192)) ([06ae808](https://github.com/erode-app/erode/commit/06ae80800da8f052e21a388592aa5014fe5809a0))
* **deps:** bump zod from 4.4.1 to 4.4.3 ([#184](https://github.com/erode-app/erode/issues/184)) ([8f7f6f0](https://github.com/erode-app/erode/commit/8f7f6f013a13284f0e5fbe5e4829c54a661df294))

## [0.9.4](https://github.com/erode-app/erode/compare/0.9.3...0.9.4) (2026-05-13)


### Build System

* **deps-dev:** bump @commitlint/cli from 20.5.0 to 20.5.3 ([#175](https://github.com/erode-app/erode/issues/175)) ([7b169ec](https://github.com/erode-app/erode/commit/7b169eccf8623938c071663202dab356421d04e3))
* **deps-dev:** bump knip from 6.9.0 to 6.12.0 ([#172](https://github.com/erode-app/erode/issues/172)) ([acd0072](https://github.com/erode-app/erode/commit/acd0072e8201a01978210c5cbf592bf036bc41d9))
* **deps:** bump @anthropic-ai/sdk from 0.92.0 to 0.95.0 ([#174](https://github.com/erode-app/erode/issues/174)) ([797c22c](https://github.com/erode-app/erode/commit/797c22c66cb552c44a356cc905afd0d19bd8cb70))
* **deps:** bump @google/genai from 1.51.0 to 1.52.0 ([#171](https://github.com/erode-app/erode/issues/171)) ([f674a29](https://github.com/erode-app/erode/commit/f674a290551e366e7007ee29740353a54d0cfe03))
* **deps:** bump @protobufjs/utf8 from 1.1.0 to 1.1.1 ([#179](https://github.com/erode-app/erode/issues/179)) ([e79a94b](https://github.com/erode-app/erode/commit/e79a94b9c531ce3e5debf208dfbaea383e69f60d))
* **deps:** bump astro from 6.1.10 to 6.2.2 ([#173](https://github.com/erode-app/erode/issues/173)) ([6844c81](https://github.com/erode-app/erode/commit/6844c81661ea7dc034a5030f115abe89026d9e8d))
* **deps:** bump fast-uri from 3.1.0 to 3.1.2 ([#178](https://github.com/erode-app/erode/issues/178)) ([c0acf3b](https://github.com/erode-app/erode/commit/c0acf3b8da0d9ee9ce6bcb6015c5dcea50647168))
* **deps:** bump fast-xml-builder from 1.1.5 to 1.2.0 ([#177](https://github.com/erode-app/erode/issues/177)) ([248ce0b](https://github.com/erode-app/erode/commit/248ce0b299093e0a447f5d5db95fa7c9ebbb8076))
* **deps:** bump protobufjs from 7.5.5 to 7.5.8 ([#181](https://github.com/erode-app/erode/issues/181)) ([71391ea](https://github.com/erode-app/erode/commit/71391ea7cc5f0b00b098b4e3bebd9e5e013e17cd))

## [0.9.3](https://github.com/erode-app/erode/compare/0.9.2...0.9.3) (2026-05-06)


### Bug Fixes

* **core:** tune provider generation and drift coverage ([#170](https://github.com/erode-app/erode/issues/170)) ([6d37ad3](https://github.com/erode-app/erode/commit/6d37ad38d9df001509f1f626b0a6f34e1ff9c01a))

### Notes

* Provider calls now use shared generation profiles instead of raw stage-level token
  counts. Each provider maps the same intent to its own output budget and reasoning
  settings.
* OpenAI now uses the Responses API with `gpt-5-mini` and `gpt-5` as the default
  fast and advanced models. Anthropic defaults were updated to `claude-haiku-4-5`
  and `claude-sonnet-4-6`.
* Gemini and OpenAI now tune reasoning by phase. Extraction stays cheap, model
  updates get more room, and drift analysis keeps the stronger model without
  spending extra reasoning by default.
* Drift analysis now has to account for every added dependency and includes code
  evidence in the dependency section. This makes missed relationships and new
  component links easier to spot in review.
* Provider truncation errors now name the output budget that ran out, so failures are
  easier to diagnose and retry with a smaller change.


### Build System

* **deps-dev:** bump @commitlint/config-conventional from 20.5.0 to 20.5.3 ([#165](https://github.com/erode-app/erode/issues/165)) ([0857f24](https://github.com/erode-app/erode/commit/0857f2423c6a7c405d14447281303cf0ec339de7))
* **deps-dev:** bump eslint from 10.2.1 to 10.3.0 ([#167](https://github.com/erode-app/erode/issues/167)) ([8175c0f](https://github.com/erode-app/erode/commit/8175c0f8d2169167e6945d4ef86a9dbc8fc6cc8c))
* **deps:** bump @anthropic-ai/sdk from 0.91.1 to 0.92.0 ([#164](https://github.com/erode-app/erode/issues/164)) ([b903b1e](https://github.com/erode-app/erode/commit/b903b1ece5f633d492ad87d2a533110ab459bb41))
* **deps:** bump @google/genai from 1.50.1 to 1.51.0 ([#168](https://github.com/erode-app/erode/issues/168)) ([18d8a4e](https://github.com/erode-app/erode/commit/18d8a4eff7f7be2762f291cc5874058a58770159))
* **deps:** bump likec4 from 1.54.0 to 1.56.0 ([#166](https://github.com/erode-app/erode/issues/166)) ([33e5433](https://github.com/erode-app/erode/commit/33e5433d935d1dfc69e280ae9444612b01794c28))

## [0.9.2](https://github.com/erode-app/erode/compare/0.9.1...0.9.2) (2026-04-30)


### Build System

* **deps-dev:** bump @astrojs/check from 0.9.8 to 0.9.9 ([#161](https://github.com/erode-app/erode/issues/161)) ([dcbddac](https://github.com/erode-app/erode/commit/dcbddac0399df782111559db580a72701b5f202a))
* **deps-dev:** bump knip from 6.6.1 to 6.9.0 ([#154](https://github.com/erode-app/erode/issues/154)) ([a595e7f](https://github.com/erode-app/erode/commit/a595e7fbc899cb9f9567a2430f5000ac50523aab))
* **deps-dev:** bump prettier from 3.8.1 to 3.8.3 ([#159](https://github.com/erode-app/erode/issues/159)) ([e3317ae](https://github.com/erode-app/erode/commit/e3317aefdd310a3282c06cca9436aa6d84602dee))
* **deps-dev:** bump typescript from 5.9.3 to 6.0.3 ([#143](https://github.com/erode-app/erode/issues/143)) ([096c270](https://github.com/erode-app/erode/commit/096c270cc9c2c31232bf52116879615a1d1a75a3))
* **deps:** bump @anthropic-ai/sdk from 0.89.0 to 0.91.1 ([#152](https://github.com/erode-app/erode/issues/152)) ([e68c0c6](https://github.com/erode-app/erode/commit/e68c0c601a02662ce6216373248239ea6a101dfb))
* **deps:** bump @astrojs/starlight from 0.38.2 to 0.38.4 ([#153](https://github.com/erode-app/erode/issues/153)) ([d7e60ac](https://github.com/erode-app/erode/commit/d7e60ac0be17e4533408239e24a181eec5cdd71d))
* **deps:** bump astro from 6.1.6 to 6.1.10 ([#163](https://github.com/erode-app/erode/issues/163)) ([7fa6d64](https://github.com/erode-app/erode/commit/7fa6d6460a2d9a11ff5fd51fa1df3a0abf613dd5))
* **deps:** bump openai from 6.34.0 to 6.35.0 ([#162](https://github.com/erode-app/erode/issues/162)) ([64a3fb4](https://github.com/erode-app/erode/commit/64a3fb4a9d956809bf8bda76f081fcb0f15dd493))
* **deps:** bump postcss from 8.5.6 to 8.5.12 ([#157](https://github.com/erode-app/erode/issues/157)) ([565ee09](https://github.com/erode-app/erode/commit/565ee096662750863d0c2eb54a63dc60f356e95d))
* **deps:** bump smol-toml and markdownlint-cli2 ([#149](https://github.com/erode-app/erode/issues/149)) ([4ea7584](https://github.com/erode-app/erode/commit/4ea7584969b5eb0fd7d47f7dc51c05f08b14180a))
* **deps:** bump starlight-links-validator from 0.23.0 to 0.24.0 ([#156](https://github.com/erode-app/erode/issues/156)) ([3b4e043](https://github.com/erode-app/erode/commit/3b4e0439bfde1bec8003785ad7925ae9fd0b299c))
* **deps:** bump typescript-eslint from 8.58.2 to 8.59.1 ([#155](https://github.com/erode-app/erode/issues/155)) ([31cf028](https://github.com/erode-app/erode/commit/31cf028ca6c9004f72dbbb12d601501433fa03c7))
* **deps:** bump zod from 4.3.6 to 4.4.1 ([#160](https://github.com/erode-app/erode/issues/160)) ([b2a5ba8](https://github.com/erode-app/erode/commit/b2a5ba8886f7ae37e248df2f34a131f3613b8c26))

## [0.9.1](https://github.com/erode-app/erode/compare/0.9.0...0.9.1) (2026-04-23)


### Build System

* **deps-dev:** bump @vitest/coverage-v8 from 4.1.3 to 4.1.5 ([#144](https://github.com/erode-app/erode/issues/144)) ([ce00993](https://github.com/erode-app/erode/commit/ce0099303be1a047c17081757f0a8c48291a5b7e))
* **deps-dev:** bump eslint from 10.2.0 to 10.2.1 ([#142](https://github.com/erode-app/erode/issues/142)) ([0eb4797](https://github.com/erode-app/erode/commit/0eb4797d6e9389e065517d1e472f5a0184ca0766))
* **deps-dev:** bump knip from 6.3.0 to 6.4.1 ([#139](https://github.com/erode-app/erode/issues/139)) ([e3a87c9](https://github.com/erode-app/erode/commit/e3a87c91d2f635a8414439f823501b9b59a15db1))
* **deps-dev:** bump knip from 6.4.1 to 6.6.1 ([#145](https://github.com/erode-app/erode/issues/145)) ([51ad966](https://github.com/erode-app/erode/commit/51ad9660192f368483a3704dfde9f01e83cff11b))
* **deps:** bump @anthropic-ai/sdk from 0.88.0 to 0.89.0 ([#138](https://github.com/erode-app/erode/issues/138)) ([9955217](https://github.com/erode-app/erode/commit/99552176209e7aceb759a0577928046c657a7b0a))
* **deps:** bump @google/genai from 1.50.0 to 1.50.1 ([#141](https://github.com/erode-app/erode/issues/141)) ([29fad4b](https://github.com/erode-app/erode/commit/29fad4b1beacf46920b4febb28786359c3ce0089))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.60.1 to 4.60.2 ([#146](https://github.com/erode-app/erode/issues/146)) ([57ce1fb](https://github.com/erode-app/erode/commit/57ce1fbf8ce173dc925c2ba83c43f45f009e387f))
* **deps:** bump dotenv from 17.4.1 to 17.4.2 ([#136](https://github.com/erode-app/erode/issues/136)) ([9ee5f25](https://github.com/erode-app/erode/commit/9ee5f2580b216e5851305f32ef3883098227326c))
* **deps:** bump fast-xml-parser from 5.5.10 to 5.7.1 ([#148](https://github.com/erode-app/erode/issues/148)) ([f3618be](https://github.com/erode-app/erode/commit/f3618be0ad75d4ea2d5b53f5347ce9238b4aa9a6))
* **deps:** bump openai from 6.33.0 to 6.34.0 ([#135](https://github.com/erode-app/erode/issues/135)) ([3ced357](https://github.com/erode-app/erode/commit/3ced35794052fe1459698db119a218d00b8ec5a6))
* **deps:** bump protobufjs from 7.5.4 to 7.5.5 ([#147](https://github.com/erode-app/erode/issues/147)) ([3ee4d48](https://github.com/erode-app/erode/commit/3ee4d484bea03f02a3e46000a846231cb9588c94))
* **deps:** bump typescript-eslint from 8.58.1 to 8.58.2 ([#137](https://github.com/erode-app/erode/issues/137)) ([b94e389](https://github.com/erode-app/erode/commit/b94e389a80d74dd99bd9f9d3a003fe8af08372f7))

## [0.9.0](https://github.com/erode-app/erode/compare/0.8.2...0.9.0) (2026-04-14)


### Features

* enhance model-patch prompt with LikeC4 DSL syntax guide ([#126](https://github.com/erode-app/erode/issues/126)) ([c0d424d](https://github.com/erode-app/erode/commit/c0d424d07d47a60155c58fad06412db9680832be))
* **web:** publish erode-check skill via agent skills discovery ([#127](https://github.com/erode-app/erode/issues/127)) ([da7d7e1](https://github.com/erode-app/erode/commit/da7d7e1503821e1912f8547480fa1b306c7a418a))


### Bug Fixes

* **web:** bump upload-pages-artifact to v5 for hidden files support ([5dad718](https://github.com/erode-app/erode/commit/5dad7189f4b56d2d778d8fdf80b893e5e19984b8))
* **web:** include hidden files in pages artifact upload ([cfd2101](https://github.com/erode-app/erode/commit/cfd21016f7d5b5fd68fba515a34bfb798f8678df))


### Build System

* **deps-dev:** bump @vitest/coverage-v8 from 4.1.2 to 4.1.3 ([#120](https://github.com/erode-app/erode/issues/120)) ([baa11f9](https://github.com/erode-app/erode/commit/baa11f951b93f6cf9063b2ec0c85b1b4d84e1644))
* **deps-dev:** bump eslint-plugin-astro from 1.6.0 to 1.7.0 ([#134](https://github.com/erode-app/erode/issues/134)) ([67a42c6](https://github.com/erode-app/erode/commit/67a42c6aa316fe4b950b39b7bad75d58aa392172))
* **deps-dev:** bump vitest from 4.1.2 to 4.1.3 ([#119](https://github.com/erode-app/erode/issues/119)) ([8914e42](https://github.com/erode-app/erode/commit/8914e4292aa78cb0d654b330fbde0914086be00c))
* **deps:** bump @anthropic-ai/sdk from 0.82.0 to 0.88.0 ([#131](https://github.com/erode-app/erode/issues/131)) ([c9c7191](https://github.com/erode-app/erode/commit/c9c7191bf5d9c9725e8d2eb9d0a4c7d127fe41d9))
* **deps:** bump @google/genai from 1.48.0 to 1.50.0 ([#132](https://github.com/erode-app/erode/issues/132)) ([fb9acbf](https://github.com/erode-app/erode/commit/fb9acbfd21331cf8f996a50054376274bff5a56d))
* **deps:** bump astro from 6.1.4 to 6.1.5 ([#124](https://github.com/erode-app/erode/issues/124)) ([2ec1ecd](https://github.com/erode-app/erode/commit/2ec1ecddf64a9e76104e212ca54340f3888475b2))
* **deps:** bump astro from 6.1.5 to 6.1.6 ([#130](https://github.com/erode-app/erode/issues/130)) ([6e45c27](https://github.com/erode-app/erode/commit/6e45c27d6554616755c1aabb7a383a2ab00f1649))
* **deps:** bump likec4 from 1.53.0 to 1.54.0 ([#121](https://github.com/erode-app/erode/issues/121)) ([3dfa815](https://github.com/erode-app/erode/commit/3dfa815a294142b205c24c53380cd2e2a7c7ebf8))
* **deps:** bump starlight-links-validator from 0.21.0 to 0.22.0 ([#123](https://github.com/erode-app/erode/issues/123)) ([e55626b](https://github.com/erode-app/erode/commit/e55626b86e30002e4e8a7e79650a968ffb7a50d9))
* **deps:** bump starlight-links-validator from 0.22.0 to 0.23.0 ([#129](https://github.com/erode-app/erode/issues/129)) ([d7e541b](https://github.com/erode-app/erode/commit/d7e541b56d7b0f0c737de47fed4651a088215aea))
* **deps:** bump typescript-eslint from 8.58.0 to 8.58.1 ([#122](https://github.com/erode-app/erode/issues/122)) ([e10dda1](https://github.com/erode-app/erode/commit/e10dda1358a8b05dafba450241ef9341fe187b8e))

## [0.8.2](https://github.com/erode-app/erode/compare/0.8.1...0.8.2) (2026-04-08)


### Build System

* **deps-dev:** bump @types/node from 24.12.0 to 24.12.2 ([#115](https://github.com/erode-app/erode/issues/115)) ([54710b2](https://github.com/erode-app/erode/commit/54710b2a40947150c5532981c2707219dcaf930d))
* **deps-dev:** bump eslint from 10.1.0 to 10.2.0 ([#116](https://github.com/erode-app/erode/issues/116)) ([a2f8d2e](https://github.com/erode-app/erode/commit/a2f8d2e8a5a45923d984f7a2325b05e8ef6b37b2))
* **deps-dev:** bump knip from 6.1.1 to 6.2.0 ([#107](https://github.com/erode-app/erode/issues/107)) ([ae8f736](https://github.com/erode-app/erode/commit/ae8f73622a5263b248a66e4c0d45e53f33fefa7d))
* **deps-dev:** bump knip from 6.2.0 to 6.3.0 ([#113](https://github.com/erode-app/erode/issues/113)) ([18b944d](https://github.com/erode-app/erode/commit/18b944d1065a56b3ec837cb8cb3c4bd1613ef8fa))
* **deps:** bump @anthropic-ai/sdk from 0.81.0 to 0.82.0 ([#111](https://github.com/erode-app/erode/issues/111)) ([fb0e4ac](https://github.com/erode-app/erode/commit/fb0e4acef4cb3e4ee5ad19bd4bb90cd21253466f))
* **deps:** bump @google/genai from 1.47.0 to 1.48.0 ([#108](https://github.com/erode-app/erode/issues/108)) ([0b8e6ea](https://github.com/erode-app/erode/commit/0b8e6eaf83635b342054e4d19a495fce75ed7c5b))
* **deps:** bump astro from 6.1.2 to 6.1.4 ([#114](https://github.com/erode-app/erode/issues/114)) ([79924f8](https://github.com/erode-app/erode/commit/79924f8045fbedd16f7e9e30a719d5bc0fa0eb94))
* **deps:** bump dotenv from 17.3.1 to 17.4.0 ([#110](https://github.com/erode-app/erode/issues/110)) ([a36fbab](https://github.com/erode-app/erode/commit/a36fbab3c934f02f929a0262bda019ab706aa733))
* **deps:** bump dotenv from 17.4.0 to 17.4.1 ([#117](https://github.com/erode-app/erode/issues/117)) ([e616364](https://github.com/erode-app/erode/commit/e616364d36a8e5a727b57739d530042d1a020c6d))
* **deps:** bump openai from 6.32.0 to 6.33.0 ([#109](https://github.com/erode-app/erode/issues/109)) ([64552ac](https://github.com/erode-app/erode/commit/64552ac91d0b1fffc3c6a234d2b916bdd9eda099))
* **web:** downgrade typescript to ^5.8.3 for audit fix ([#118](https://github.com/erode-app/erode/issues/118)) ([d6cc975](https://github.com/erode-app/erode/commit/d6cc975e681ec2421fb24b85fe7029740377c469))

## [0.8.1](https://github.com/erode-app/erode/compare/0.8.0...0.8.1) (2026-04-01)


### Build System

* **deps-dev:** bump @vitest/coverage-v8 from 4.1.0 to 4.1.1 ([#90](https://github.com/erode-app/erode/issues/90)) ([1d6690d](https://github.com/erode-app/erode/commit/1d6690d87ee321be68dd569ab9f50faa1426c2e5))
* **deps-dev:** bump @vitest/coverage-v8 from 4.1.1 to 4.1.2 ([#104](https://github.com/erode-app/erode/issues/104)) ([dfb467f](https://github.com/erode-app/erode/commit/dfb467f3ff39efcb8a3a49ac28e5ae42b79a970c))
* **deps-dev:** bump knip from 6.0.2 to 6.0.5 ([#89](https://github.com/erode-app/erode/issues/89)) ([e7ef8e3](https://github.com/erode-app/erode/commit/e7ef8e354d0bfdc29a8d4bf2706a04facac54c3e))
* **deps-dev:** bump knip from 6.0.5 to 6.1.0 ([#100](https://github.com/erode-app/erode/issues/100)) ([a88f0d1](https://github.com/erode-app/erode/commit/a88f0d1ef21c38d8439f8fff429960e953a6ead4))
* **deps-dev:** bump knip from 6.1.0 to 6.1.1 ([#102](https://github.com/erode-app/erode/issues/102)) ([9e71808](https://github.com/erode-app/erode/commit/9e7180800d686f123ba27449f8fd94bab340997e))
* **deps-dev:** bump typescript from 5.9.3 to 6.0.2 ([#91](https://github.com/erode-app/erode/issues/91)) ([f2e9b7b](https://github.com/erode-app/erode/commit/f2e9b7b350cb8d795ee27c8278a01d48e2942b86))
* **deps-dev:** bump vitest from 4.1.0 to 4.1.1 ([#88](https://github.com/erode-app/erode/issues/88)) ([a663b12](https://github.com/erode-app/erode/commit/a663b12a917b8cfd483e180e3cf657f8a1f8ee48))
* **deps-dev:** bump vitest from 4.1.1 to 4.1.2 ([#97](https://github.com/erode-app/erode/issues/97)) ([62210cd](https://github.com/erode-app/erode/commit/62210cd0373bccfe9c15cdbc140dc07b2afedc2c))
* **deps:** bump @anthropic-ai/sdk from 0.80.0 to 0.81.0 ([#106](https://github.com/erode-app/erode/issues/106)) ([f210106](https://github.com/erode-app/erode/commit/f210106ec3ab41cbd659ca2387310fa30e0865dc))
* **deps:** bump @google/genai from 1.45.0 to 1.46.0 ([#92](https://github.com/erode-app/erode/issues/92)) ([fd10b80](https://github.com/erode-app/erode/commit/fd10b8060653549c3b4875a291e05d2ca2bb444e))
* **deps:** bump @google/genai from 1.46.0 to 1.47.0 ([#105](https://github.com/erode-app/erode/issues/105)) ([cefb278](https://github.com/erode-app/erode/commit/cefb27856245bf869df740bcde9bd37023e26858))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.60.0 to 4.60.1 ([#96](https://github.com/erode-app/erode/issues/96)) ([17c56eb](https://github.com/erode-app/erode/commit/17c56eb24aab9bccd48ff34bbf73bcb4c7d07fab))
* **deps:** bump astro from 6.0.8 to 6.1.2 ([#99](https://github.com/erode-app/erode/issues/99)) ([f3c14ca](https://github.com/erode-app/erode/commit/f3c14ca30d343ae153ea6c985b1917c0eb2263eb))
* **deps:** bump minimatch from 10.2.4 to 10.2.5 ([#98](https://github.com/erode-app/erode/issues/98)) ([17bf058](https://github.com/erode-app/erode/commit/17bf0584544cfe6369eefc226badb3c7a61d1c83))
* **deps:** bump picomatch from 2.3.1 to 2.3.2 ([#94](https://github.com/erode-app/erode/issues/94)) ([43cb17d](https://github.com/erode-app/erode/commit/43cb17d6ce5e4c4d926fb7b550c8552a69170aa6))
* **deps:** bump starlight-links-validator from 0.20.1 to 0.21.0 ([#103](https://github.com/erode-app/erode/issues/103)) ([814af27](https://github.com/erode-app/erode/commit/814af2725a9057595f87d96c6a21fd71bff2b181))
* **deps:** bump typescript-eslint from 8.57.1 to 8.58.0 ([#101](https://github.com/erode-app/erode/issues/101)) ([9771f0a](https://github.com/erode-app/erode/commit/9771f0a217a8c01b2e1457887b335d70dbc16e8f))

## [0.8.0](https://github.com/erode-app/erode/compare/0.7.1...0.8.0) (2026-03-23)


### Features

* **core:** add post-patch formatting via LikeC4 SDK ([#76](https://github.com/erode-app/erode/issues/76)) ([1ba3c49](https://github.com/erode-app/erode/commit/1ba3c49903857b14e73efc24014ff3f4d06b0318))


### Bug Fixes

* **core:** use beforeAll in LikeC4 integration tests ([f582825](https://github.com/erode-app/erode/commit/f582825d8560a753a582db8fd5d1f76385b5abef))


### Build System

* **deps-dev:** bump @astrojs/check from 0.9.7 to 0.9.8 ([#83](https://github.com/erode-app/erode/issues/83)) ([e04fccd](https://github.com/erode-app/erode/commit/e04fccd33872f6862b4c3154dbf5b716757b7925))
* **deps-dev:** bump @commitlint/cli from 20.4.3 to 20.5.0 ([#73](https://github.com/erode-app/erode/issues/73)) ([838447b](https://github.com/erode-app/erode/commit/838447bd1d291542eeab377dbe86c9ee2903514e))
* **deps-dev:** bump @commitlint/config-conventional from 20.4.3 to 20.5.0 ([#69](https://github.com/erode-app/erode/issues/69)) ([15ca5fd](https://github.com/erode-app/erode/commit/15ca5fdf2f445f8c34e3507ef981af8d93800af9))
* **deps-dev:** bump @vitest/coverage-v8 from 4.0.18 to 4.1.0 ([#70](https://github.com/erode-app/erode/issues/70)) ([e949b60](https://github.com/erode-app/erode/commit/e949b605508438a72485f30267453c83a2dc435d))
* **deps-dev:** bump eslint from 10.0.3 to 10.1.0 ([#79](https://github.com/erode-app/erode/issues/79)) ([8c7b1d9](https://github.com/erode-app/erode/commit/8c7b1d95ff84daf7d478c2b5054807b987cfbbea))
* **deps-dev:** bump knip from 5.86.0 to 5.88.0 ([#74](https://github.com/erode-app/erode/issues/74)) ([2fe2525](https://github.com/erode-app/erode/commit/2fe2525857a2b8bdffd28004125d19aa2d252eab))
* **deps-dev:** bump knip from 5.88.0 to 6.0.2 ([#85](https://github.com/erode-app/erode/issues/85)) ([bfc9787](https://github.com/erode-app/erode/commit/bfc97870d285af050492d473b5b6592804770524))
* **deps-dev:** bump markdownlint-cli2 from 0.21.0 to 0.22.0 ([#78](https://github.com/erode-app/erode/issues/78)) ([442d321](https://github.com/erode-app/erode/commit/442d32197a56f88d16e68447cb63f1d6c4ca8224))
* **deps:** bump @anthropic-ai/sdk from 0.78.0 to 0.80.0 ([#84](https://github.com/erode-app/erode/issues/84)) ([da65d37](https://github.com/erode-app/erode/commit/da65d37fadb1878001d1763fc79862546bb024ce))
* **deps:** bump @astrojs/starlight from 0.38.1 to 0.38.2 ([#86](https://github.com/erode-app/erode/issues/86)) ([953157b](https://github.com/erode-app/erode/commit/953157b17ea8b40bad3820a21b20c8e0de4c5253))
* **deps:** bump @rollup/rollup-linux-x64-gnu from 4.59.0 to 4.60.0 ([#77](https://github.com/erode-app/erode/issues/77)) ([36057dd](https://github.com/erode-app/erode/commit/36057dd418034d67cc4ca82ea012c8ab6a941e3b))
* **deps:** bump astro from 6.0.4 to 6.0.6 ([#72](https://github.com/erode-app/erode/issues/72)) ([5a2f42a](https://github.com/erode-app/erode/commit/5a2f42a97f9f7ccc4b35fda3893ae5fd898697d5))
* **deps:** bump astro from 6.0.6 to 6.0.8 ([#82](https://github.com/erode-app/erode/issues/82)) ([943a335](https://github.com/erode-app/erode/commit/943a335842e61329f2192117be334b859ad77a41))
* **deps:** bump openai from 6.29.0 to 6.32.0 ([#81](https://github.com/erode-app/erode/issues/81)) ([21c31ea](https://github.com/erode-app/erode/commit/21c31eaa4e8ee585448ca7f04a8a088958ba58c8))
* **deps:** bump starlight-links-validator from 0.20.0 to 0.20.1 ([#80](https://github.com/erode-app/erode/issues/80)) ([1bea611](https://github.com/erode-app/erode/commit/1bea6116dbd57411f3eb64831c49d3a79fa9d610))
* **deps:** bump typescript-eslint from 8.57.0 to 8.57.1 ([#71](https://github.com/erode-app/erode/issues/71)) ([718e5e5](https://github.com/erode-app/erode/commit/718e5e57c6e1454b9106a7876a284dd80c009c76))

## [0.7.1](https://github.com/erode-app/erode/compare/0.7.0...0.7.1) (2026-03-16)


### Build System

* **deps-dev:** bump @astrojs/check from 0.9.6 to 0.9.7 ([#57](https://github.com/erode-app/erode/issues/57)) ([d741392](https://github.com/erode-app/erode/commit/d7413924d0c39c623169ec0cd1aff460b3042eb5))
* **deps-dev:** bump vitest from 4.0.18 to 4.1.0 ([#63](https://github.com/erode-app/erode/issues/63)) ([037c8bf](https://github.com/erode-app/erode/commit/037c8bff5cd21a90280e0c94bf5624db2e53a647))
* **deps:** bump @google/genai from 1.44.0 to 1.45.0 ([#64](https://github.com/erode-app/erode/issues/64)) ([11cc26f](https://github.com/erode-app/erode/commit/11cc26f76d62427965ba80d37f0c29ce11e50955))
* **deps:** bump astro from 6.0.3 to 6.0.4 ([#65](https://github.com/erode-app/erode/issues/65)) ([6b94595](https://github.com/erode-app/erode/commit/6b945953f13f1d2a76fb05eed3a9183c0cdc5472))
* **deps:** bump likec4 from 1.51.0 to 1.52.0 ([#55](https://github.com/erode-app/erode/issues/55)) ([59a3fd8](https://github.com/erode-app/erode/commit/59a3fd80ea956389603eee79cdd02fbaa98acb89))
* **deps:** bump openai from 6.27.0 to 6.29.0 ([#67](https://github.com/erode-app/erode/issues/67)) ([773dd23](https://github.com/erode-app/erode/commit/773dd2300f0817ba9f14dad2a82e82c72add5165))
* **deps:** bump starlight-blog from 0.26.0 to 0.26.1 ([#66](https://github.com/erode-app/erode/issues/66)) ([c0f50f5](https://github.com/erode-app/erode/commit/c0f50f580c5c5e8f88295a6402c28af5ea4630d2))
* **deps:** bump typescript-eslint from 8.56.1 to 8.57.0 ([#53](https://github.com/erode-app/erode/issues/53)) ([9749e10](https://github.com/erode-app/erode/commit/9749e100afc6a623cdfc6a9b8a6f79e9adc04a61))
* **web:** upgrade to Astro v6 ([#61](https://github.com/erode-app/erode/issues/61)) ([4879f17](https://github.com/erode-app/erode/commit/4879f1761fc0ad9d9b82cc1ab7302c25dc3659b4))

## [0.7.0](https://github.com/erode-app/erode/compare/0.6.0...0.7.0) (2026-03-08)


### Features

* **core:** use gemini-2.5-pro as default advanced model ([#52](https://github.com/erode-app/erode/issues/52)) ([42178c9](https://github.com/erode-app/erode/commit/42178c9be2b214b893c0e57674ab3c8cf69035b9))


### Build System

* **deps-dev:** bump knip from 5.85.0 to 5.86.0 ([#51](https://github.com/erode-app/erode/issues/51)) ([ee831c6](https://github.com/erode-app/erode/commit/ee831c605c9a047f21b198aca16a7120137b3e8d))
* **deps:** bump the non-major-updates group with 4 updates ([#44](https://github.com/erode-app/erode/issues/44)) ([5dd8c76](https://github.com/erode-app/erode/commit/5dd8c766d2fe29397de7c7ababf16357df304f96))

## [0.6.0](https://github.com/erode-app/erode/compare/0.5.0...0.6.0) (2026-03-07)


### Features

* add erode check command, npm publishing, and Claude Code skill ([#39](https://github.com/erode-app/erode/issues/39)) ([712a642](https://github.com/erode-app/erode/commit/712a64238b97a00133a0c02e8554c6628be4a9b9))

## [0.5.0](https://github.com/erode-app/erode/compare/0.4.0...0.5.0) (2026-03-05)


### Features

* **web:** regenerate video with GIF and updated mocks ([c8a55ac](https://github.com/erode-app/erode/commit/c8a55ac499cdf7bca0d219ae0ffef970820eaac5))


### Bug Fixes

* harden input validation and sensitive data handling ([#35](https://github.com/erode-app/erode/issues/35)) ([8ac2424](https://github.com/erode-app/erode/commit/8ac2424f43fd108aab3aba2990f2a37be4affcad))
* loop HTML sanitization until stable to handle nested tags ([#37](https://github.com/erode-app/erode/issues/37)) ([123a1bd](https://github.com/erode-app/erode/commit/123a1bddcd1c3df01e6e20842c063908a9147337))
* **release:** use pull_request_target for dependabot auto-merge ([69e573c](https://github.com/erode-app/erode/commit/69e573cb8b83f26bfb6e4e9e1c074bb48faf06fd))
* support GitLab and Bitbucket repository URLs in adapters ([#36](https://github.com/erode-app/erode/issues/36)) ([8687790](https://github.com/erode-app/erode/commit/868779034eeac39a13aec3996105747dd7701803))


### Build System

* **deps:** bump @google/genai from 1.43.0 to 1.44.0 in the non-major-updates group ([#34](https://github.com/erode-app/erode/issues/34)) ([05a1395](https://github.com/erode-app/erode/commit/05a139501039b0fe9eb2429cca80ebcf7356cae9))
* **deps:** bump docker/login-action from 3 to 4 ([#30](https://github.com/erode-app/erode/issues/30)) ([bfd416b](https://github.com/erode-app/erode/commit/bfd416badb068b6ca6b0312d24e8c0a802e12e09))
* **deps:** bump docker/setup-qemu-action from 3 to 4 ([#31](https://github.com/erode-app/erode/issues/31)) ([baef1f4](https://github.com/erode-app/erode/commit/baef1f42c2f16dd2b28af65904bc7a81bf298ebb))
* **deps:** bump the non-major-updates group with 3 updates ([#29](https://github.com/erode-app/erode/issues/29)) ([d30efaa](https://github.com/erode-app/erode/commit/d30efaa02dc2973db73be0bb476e06b8d3284470))
* **deps:** upgrade eslint from v9 to v10 ([#28](https://github.com/erode-app/erode/issues/28)) ([5fd1589](https://github.com/erode-app/erode/commit/5fd158933c2926a41d6f336bce73d5ff5e289214))
* **release:** show build commits in release notes ([b10e0fb](https://github.com/erode-app/erode/commit/b10e0fbbab0e53a5207892564f23398ba8cbb53b))

## [0.4.0](https://github.com/erode-app/erode/compare/0.3.0...0.4.0) (2026-03-04)


### Features

* **web:** add mock GitHub screenshots for product video ([#23](https://github.com/erode-app/erode/issues/23)) ([6e17d43](https://github.com/erode-app/erode/commit/6e17d43767c0c96b00f8fd1eb9e9802396659813))
* **web:** add video section to landing page and README ([61f9423](https://github.com/erode-app/erode/commit/61f9423bbbbbe73a9b20859e7a2e1881d8e86969))
* **web:** improve video text readability and slide pacing ([913093c](https://github.com/erode-app/erode/commit/913093c02e5b3a8e2e44f91d66ec500fdc7fd00d))


### Code Refactoring

* **cli:** replace ink/react with plain console output ([#25](https://github.com/erode-app/erode/issues/25)) ([aa616fd](https://github.com/erode-app/erode/commit/aa616fd88d4b14c6088ab2544f975e3bbe333f7f))

## [0.3.0](https://github.com/erode-app/erode/compare/0.2.0...0.3.0) (2026-03-03)


### Features

* **core:** deterministic model patching, new component detection, and remote model repo support ([#15](https://github.com/erode-app/erode/issues/15)) ([d024e26](https://github.com/erode-app/erode/commit/d024e265bd31b36eab7db0f668186b48f2962b18))


### Bug Fixes

* **core:** handle 403 on locked PR conversations gracefully ([#18](https://github.com/erode-app/erode/issues/18)) ([e08089f](https://github.com/erode-app/erode/commit/e08089fb75eaa1591fedb68104cfb3e008a7f764))

## [0.2.0](https://github.com/erode-app/erode/compare/erode-monorepo-0.1.1...erode-monorepo-0.2.0) (2026-02-28)


### Features

* add docs-voice skill for documentation tone enforcement ([a472f0a](https://github.com/erode-app/erode/commit/a472f0ace78f441b902e498c111330231a6b2e5a))
* **web:** add nginx caching and security headers ([fb2ad49](https://github.com/erode-app/erode/commit/fb2ad49fd20270cbc8c851e529bf749cfc22d81f))


### Bug Fixes

* declare TARGETPLATFORM ARG in Dockerfile stages ([9f2feb9](https://github.com/erode-app/erode/commit/9f2feb935ff2e5655b005060835b324eb43caab2))
* isolate npm cache per platform in Docker multi-platform builds ([a37d10e](https://github.com/erode-app/erode/commit/a37d10e91ac67c4316ef1f2f22b80bb3b6d2c329))
* pin Docker image to erode:0 instead of latest ([824b7df](https://github.com/erode-app/erode/commit/824b7dfb3823622a95f4ed192af00f95c6a2b5a4))
* rename GitHub Action for Marketplace publishing ([7e48086](https://github.com/erode-app/erode/commit/7e480867334975f84e73bd47e425a80618926c1b))
