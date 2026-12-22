## Release [v10.1.0](https://github.com/sourcefuse/loopback4-authorization/compare/v10.0.0..v10.1.0) December 22, 2026
Welcome to the December 22, 2026 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/174) :- [feat(deps): move to loopback 8 ](https://github.com/sourcefuse/loopback4-authorization/commit/257db84be41ed17c8d6120421cf7c8a9d714586e) was commited on December 21, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - - bump @loopback/core to ^8.0.0 and the dev packages @loopback/boot and
      
      -  @loopback/context to ^9.0.0 and @loopback/rest to ^16.0.0
      
      - - override @loopback/core to the root copy because loopback 8 packages still
      
      -  peer @loopback/core ^7, and pin @loopback/repository to ^9.0.0 so the dev
      
      -  tree keeps one copy of it
      
      - - relock with npm 10; no source changes were needed
      
      - GH-174
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.0](https://github.com/sourcefuse/loopback4-authorization/compare/v9.0.1..v10.0.0) December 14, 2026
Welcome to the December 14, 2026 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [chore(deps): compile with typescript 7 and support node 26 ](https://github.com/sourcefuse/loopback4-authorization/commit/c9fb7e2a807726bafd688f0ec83bb0dd33b5f6d8) was commited on December 3, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - move dev tooling to @loopback/build 13, eslint-config 17, testlab 9,
      
      - @types/node 22 and typescript-eslint ~8.72.2. lb-tsc compiles with typescript 7
      
      - (@typescript/native) and typescript is aliased to the typescript 6 api for
      
      - eslint.
      
      - add node 26 to engines and the ci matrix. runtime stays on loopback 7.
      
      - drop the unused catch binding in the authorization action provider and add
      
      - src/release_notes/ to .eslintignore, since typescript-eslint 8 fails to parse
      
      - js files outside the ts project. no behaviour change.
      
      - GH-171
      
      - BREAKING CHANGE: yes
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/Refs 169) :- [fix(deps): pin minimatch, csv-parse and hyperid and refresh the lockfile ](https://github.com/sourcefuse/loopback4-authorization/commit/907ddc8344c28bafea5ab991bb9ac68d32b78413) was commited on November 19, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * fix(deps): pin minimatch, csv-parse and hyperid and refresh the lockfile
      
      - Clears the Vantage trivy findings for brace-expansion, csv-parse, minimatch and
      
      - uuid.
      
      - - brace-expansion 5.0.9 -&gt; 5.0.13 and a lockfile refresh with npm audit fix
      
      - - casbin takes csv-parse ^7.0.2 and minimatch ^11.0.1
      
      - - @loopback/boot and @loopback/build take minimatch ^11.0.1
      
      - - hyperid ^4.0.0 (uses uuid 14), which clears uuid 8.3.2
      
      - Closes GH-169
      
      - * fix(deps): replace scoped overrides with version-selector overrides
      
      - The scoped minimatch overrides from the previous commit leaked through the
      
      - top-level hoist: eslint, mocha and typescript-estree were left on minimatch 11
      
      - instead of the ^3 and ^9 they ask for.
      
      - - hyperid@&lt;4, csv-parse@&lt;7, minimatch@&gt;=10 &lt;12 and uuid@&lt;11 selector keys
      
      - replace the scoped entries
      
      - - the keys match only vulnerable requested ranges, so other minimatch users are
      
      - untouched
      
      - - the minimatch key is spelled &gt;=10 &lt;12 because ^10 does not resolve on npm 10
      
      - - eslint and the others are back on minimatch 3.1.5 or 9.0.9; npm ls is clean
      
      - on npm 10 and 11
      
      - Refs GH-169
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/167) :- [fix(ci-cd): bump github actions to node 24 runtimes ](https://github.com/sourcefuse/loopback4-authorization/commit/1fa93244f0af56966b98382d1939ce449cd1cb94) was commited on August 19, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - Clears the Node runtime deprecation annotations on GitHub Actions runs by 
      
      - moving every first-party action to a major that declares using: node24.
      
      - - bump actions/checkout from v3 to v5 in main, release, sync-docs and trivy
      
      - - bump actions/setup-node from v3 to v5 in main
      
      - - bump actions/setup-node from v4 to v5 in release
      
      - - set release workflow node-version from &#39;22&#39; to &#39;24&#39;
      
      - - leave the CI matrix at [22, 24] to keep supported-version coverage
      
      - - leave SHA-pinned aquasecurity/trivy-action unchanged
      
      - GH-167
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.1](https://github.com/sourcefuse/loopback4-authorization/compare/v9.0.0..v9.0.1) August 11, 2026
Welcome to the August 11, 2026 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/165) :- [chore(deps): upgrade undici fixing five security advisories ](https://github.com/sourcefuse/loopback4-authorization/commit/87a04ee1c627526d47715731c89c15c3888fc452) was commited on August 11, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - upgrade undici fixing five security advisories
      
      - GH-165
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.0](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.5..v9.0.0) June 16, 2026
Welcome to the June 16, 2026 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/163) :- [refactor(chore): remove Node js 20 support ](https://github.com/sourcefuse/loopback4-authorization/commit/846281de0e92cf425cd199bcf8e3793bd96ae9f3) was commited on June 16, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - remove Node js 20 support
      
      - BREAKING CHANGE: yes
      
      - GH-163
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.5](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.4..v8.1.5) April 17, 2026
Welcome to the April 17, 2026 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [](https://github.com/sourcefuse/loopback4-authorization/commit/f6455dae7f38fc9ce2f163980475a5d81f8d32a3) was commited on April 17, 2026 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.4](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.3..v8.1.4) April 16, 2026
Welcome to the April 16, 2026 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [chore(deps): upgraded to latest dependencies ](https://github.com/sourcefuse/loopback4-authorization/commit/87e898011083fb0a6e3407cc40b19ffabbe97621) was commited on April 16, 2026 by [Vinay Gupta](mailto:vinay.gupta@sourcefuse.com)
    
      - * chore(deps): upgraded to latest dependencies
      
      - upgraded to latest dependencies
      
      - GH-161
      
      - * chore(deps): comment resolved
      
      - comment resolved
      
      - GH-161
      
      - * chore(deps): upgraded to latest dependencies, comment resolved
      
      - upgraded to latest dependencies, comment resolved
      
      - Gh-161
      
      - ---------
      
      - Co-authored-by: yeshamavani &lt;83634146+yeshamavani@users.noreply.github.com&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.3](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.2..v8.1.3) April 16, 2026
Welcome to the April 16, 2026 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/155) :- [fix(provider): remove metadata check before authorization ](https://github.com/sourcefuse/loopback4-authorization/commit/dde68f0d321426d11947ab73354713925640f01a) was commited on November 18, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - authorization should work even if no method metadata is present
      
      - GH-155
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.3](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.2..v8.1.3) November 18, 2025
Welcome to the November 18, 2025 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/155) :- [fix(provider): remove metadata check before authorization ](https://github.com/sourcefuse/loopback4-authorization/commit/dde68f0d321426d11947ab73354713925640f01a) was commited on November 18, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - authorization should work even if no method metadata is present
      
      - GH-155
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.2](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.1..v8.1.2) November 17, 2025
Welcome to the November 17, 2025 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/00) :- [](https://github.com/sourcefuse/loopback4-authorization/commit/351678061e8f78eb8238aa64b2c9b4114b99e184) was commited on November 17, 2025 by [Yesha Mavani](mailto:yesha.mavani@sourcefuse.com)
    
      - dummy commit for version update
      
      - GH-00
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/158) :- [revert(provider): revert \&#34;feat(ci-cd): add trivy scan instead of syn… ](https://github.com/sourcefuse/loopback4-authorization/commit/35a2d87556ab353211d442ab4223266db091128d) was commited on November 17, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - * revert(provider): revert \&#34;feat(ci-cd): add trivy scan instead of synk
      
      - (#152)\&#34;
      
      - This reverts commit cbdc1e3596934b4d2560c191961d2f9042b9ce08.
      
      - GH-158
      
      - * feat(ci-cd): add trivy scan
      
      - add trivy scan and fix sonar issues
      
      - GH-158
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.1](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.0..v8.1.1) November 17, 2025
Welcome to the November 17, 2025 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/155) :- [fix(provider): reverting gh 155 ](https://github.com/sourcefuse/loopback4-authorization/commit/9fa2b5eceb22fb5d26381abcf9fcafe721d85b7a) was commited on November 17, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - authorize decorator to be used inside method metadata
      
      - GH-155
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.1](https://github.com/sourcefuse/loopback4-authorization/compare/v8.1.0..v8.1.1) November 17, 2025
Welcome to the November 17, 2025 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/155) :- [fix(provider): reverting gh 155 ](https://github.com/sourcefuse/loopback4-authorization/commit/9fa2b5eceb22fb5d26381abcf9fcafe721d85b7a) was commited on November 17, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - authorize decorator to be used inside method metadata
      
      - GH-155
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.0](https://github.com/sourcefuse/loopback4-authorization/compare/v8.0.0..v8.1.0) November 14, 2025
Welcome to the November 14, 2025 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/155) :- [fix(provider): remove metadata check before authorization ](https://github.com/sourcefuse/loopback4-authorization/commit/c8aedb6881b5f53a632b89ae4a1b62fee19e322b) was commited on November 14, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - authorization should work even if no method metadata is present
      
      - GH-155
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [](https://github.com/sourcefuse/loopback4-authorization/commit/76e22ffbc09c7eecf83a7da1780e1512fbedc06c) was commited on October 28, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Updated the release workflow to improve package publishing and testing steps.
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [](https://github.com/sourcefuse/loopback4-authorization/commit/8cace73c0d0b662a30ad56c9b2d6b56428dfc33d) was commited on October 28, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Updated release workflow to improve package publishing and testing steps.
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/153) :- [chore(ci-cd): using trusted oidc publishing ](https://github.com/sourcefuse/loopback4-authorization/commit/d183f89055359402600d45ce3b7d3cce52a5dbf6) was commited on October 27, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - * chore(ci-cd): rebase
      
      - rebase
      
      - GH-153
      
      - * chore(ci-cd): rebase
      
      - rebase
      
      - GH-153
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [feat(ci-cd): add trivy scan instead of synk ](https://github.com/sourcefuse/loopback4-authorization/commit/cbdc1e3596934b4d2560c191961d2f9042b9ce08) was commited on October 27, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - add trivy scan instead of synk and fix sonarqube issues
      
      - GH-151
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.0.0](https://github.com/sourcefuse/loopback4-authorization/compare/v7.0.3..v8.0.0) September 8, 2025
Welcome to the September 8, 2025 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [refactor(chore): node and loopback packages version upgrade ](https://github.com/sourcefuse/loopback4-authorization/commit/151bdc9a29ec71d96852c91d523fe9936035b8a4) was commited on September 8, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - node and loopback packages version upgrade
      
      - BREAKING CHANGE: yes
      
      - GH-149
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.3](https://github.com/sourcefuse/loopback4-authorization/compare/v7.0.2..v7.0.3) December 18, 2024
Welcome to the December 18, 2024 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-authorization/commit/5d0714562da3bf702dc3170d8b574bf1bd613de8) was commited on December 18, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - * chore(deps): version update
      
      -  version update
      
      -  gh-0
      
      - * chore(deps): include pr 141
      
      -  include pr 141
      
      -  141
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.2](https://github.com/sourcefuse/loopback4-authorization/compare/v7.0.1..v7.0.2) June 4, 2024
Welcome to the June 4, 2024 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version updates](https://github.com/sourcefuse/loopback4-authorization/issues/130) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-authorization/commit/741835854eaeb59849d86a79213dd9373135c686) was commited on June 4, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-130
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.1](https://github.com/sourcefuse/loopback4-authorization/compare/v7.0.0..v7.0.1) May 15, 2024
Welcome to the May 15, 2024 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [Changelog not generated](https://github.com/sourcefuse/loopback4-authorization/issues/128) :- [fix(ci-cd): step to generate changelog ](https://github.com/sourcefuse/loopback4-authorization/commit/341f8154ed9fdb306cba02e8f392c91963012cd6) was commited on May 15, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - add the missing ci checks on pr
      
      -  GH-128
      
  
  - [Copy the Readme to root as well](https://github.com/sourcefuse/loopback4-authorization/issues/126) :- [docs(chore): copy the Readme to root as well ](https://github.com/sourcefuse/loopback4-authorization/commit/0fc85a206dfb4a3e6a9c48148165a60d90f31fe5) was commited on May 13, 2024 by [arpit1503khanna](mailto:108673359+arpit1503khanna@users.noreply.github.com)
    
      - copy the Readme to root as well
      
      -  GH-126
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [](https://github.com/sourcefuse/loopback4-authorization/commit/964d5c67422b68ed1f98054cab1f1b2b0ee63265) was commited on March 13, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/00) :- [chore(ci-cd): update the readme path in sync docs workflow ](https://github.com/sourcefuse/loopback4-authorization/commit/d1008920f8cd1cb3ad58964ee00536d57f09b55a) was commited on March 13, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - readme moved to docs folder
      
      -  GH-00
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v6.1.0](https://github.com/sourcefuse/loopback4-authorization/compare/v6.0.0..v6.1.0) July 14, 2023
Welcome to the July 14, 2023 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-authorization/issues/99) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-authorization/commit/aa5b1dc8f48ba02a8a3a32ba1ce8fd3a923aa0ab) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - add arc branding
      
      -  GH-99
      
  
  - [Loopback version update](https://github.com/sourcefuse/loopback4-authorization/issues/87) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-authorization/commit/05d2fed8347491f4c5238b0a3d582da5d77d1e55) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-87
      
  
  - [loopback4-authorization:add ability to override permissions passed in metadata](https://github.com/sourcefuse/loopback4-authorization/issues/95) :- [feat(provider): add ability to override metadata permissions ](https://github.com/sourcefuse/loopback4-authorization/commit/7fd0f937960f7d8822b8d58efb0409fab054c731) was commited on July 10, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - * feat(provider): add ability to override metadata permissions
      
      -  add ability to override metadata permissions with the permission object passed
      
      - by the user.
      
      -  GH-95
      
      - * feat(provider): add ability to override user permissions
      
      -  add ability to provide user permissions
      
      -  GH-95
      
      - * docs(provider): add description to overrride the permissions in readme file
      
      -  add description to overrride the permissions in readme file
      
      -  GH-95
      
  
  - [Throws not found for static files](https://github.com/sourcefuse/loopback4-authorization/issues/51) :- [docs(component): update readme for serving static files ](https://github.com/sourcefuse/loopback4-authorization/commit/b57177ec180a60c0c59aa0189cb4240751cadb0b) was commited on July 6, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - update readme for serving static files
      
      -  GH-51
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/) :- [fix(chore): fix sonar code smells ](https://github.com/sourcefuse/loopback4-authorization/commit/7c6fc277b7649131913a40c45985b87890093be3) was commited on July 6, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - * fix(chore): fix sonar code smells
      
      -  resolving sonar code smells to improve quality gate
      
      -  GH-78
      
      - * fix(chore): fix sonar code smells
      
      -  Resolving sonar code smells to improve quality gate
      
      -  GH-78
      
      - * refactor(chore): fix sonar code smells
      
      -  and rebase
      
      -  GH-78
      
      - ---------
      
      -  Co-authored-by: Shubham P &lt;shubham.prajapat@sourcefuse.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/0) :- [refactor(maintenance): remove tracking dist folder on git ](https://github.com/sourcefuse/loopback4-authorization/commit/c4223d0e5fbdefdcacbc4c7fe6428a1c9f10d698) was commited on July 6, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - it&#39;s not needed and it just contained build files from last year
      
      -  GH-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v6.0.0](https://github.com/sourcefuse/loopback4-authorization/compare/v5.1.3..v6.0.0) June 7, 2023
Welcome to the June 7, 2023 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-authorization/issues/87) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authorization/commit/1dbb12cbb7fa2f86ec2f96dd0a36551b46581230) was commited on June 1, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - Loopback version update
      
      -  GH-87
      
  
  - [Remove support for node v14](https://github.com/sourcefuse/loopback4-authorization/issues/91) :- [feat(chore): remove support for node v14,v12,v10 ](https://github.com/sourcefuse/loopback4-authorization/commit/9e526e59935ebc0e3c6344dcd078840e017814fd) was commited on May 11, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - Version 14, v12, v10 of Nodejs reached its end of life
      
      -  BREAKING CHANGE:
      
      - End of life of node v14, node v12 and node v10
      
      -  GH-91
      
  
  - [License  and Copyright Headers’ Year Upgradation](https://github.com/sourcefuse/loopback4-authorization/issues/89) :- [chore(maintenance): update license and copyright headers ](https://github.com/sourcefuse/loopback4-authorization/commit/768f2868a08129e4f8615c7ef7c61bf0144a709f) was commited on May 4, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - to reflect the year change
      
      -  GH-89
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.1.3](https://github.com/sourcefuse/loopback4-authorization/compare/v5.1.2..v5.1.3) April 24, 2023
Welcome to the April 24, 2023 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-authorization/issues/87) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authorization/commit/c36448c4412a849f25e8e24d7d6fd392a61829ed) was commited on April 24, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-87
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.1.2](https://github.com/sourcefuse/loopback4-authorization/compare/v5.1.1..v5.1.2) March 13, 2023
Welcome to the March 13, 2023 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version update](https://github.com/sourcefuse/loopback4-authorization/issues/83) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authorization/commit/820244541cc590d69588484083fb5e6c31074040) was commited on March 13, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-83
      
  
  - [Stale Bot missing in the repository](https://github.com/sourcefuse/loopback4-authorization/issues/81) :- [chore(chore): add github stale bot ](https://github.com/sourcefuse/loopback4-authorization/commit/b216e4f111256fdb1a003ac35a35eaffb80d9907) was commited on February 27, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Added stale.yml file to configure stale options
      
      -  GH-81
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.1.1](https://github.com/sourcefuse/loopback4-authorization/compare/v5.1.0..v5.1.1) February 17, 2023
Welcome to the February 17, 2023 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [Correct the changelog Format](https://github.com/sourcefuse/loopback4-authorization/issues/79) :- [fix(chore): correct the changelog format ](https://github.com/sourcefuse/loopback4-authorization/commit/edc06409cf17bd74157bf2b8e4c350b0b6a03e53) was commited on February 17, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - now issue description will be visible
      
      -  GH-79
      
  
  - [Package Update :  loopback4-authorization](https://github.com/sourcefuse/loopback4-authorization/issues/76) :- [fix(chore): remove all current vulnerability of loopback4-authorization ](https://github.com/sourcefuse/loopback4-authorization/commit/2da3301b1922c1ec0cc61ff6130c4b34aa84f7da) was commited on February 17, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - remove all current vulnerability of loopback4-authorization
      
      -  GH-76
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.1.0](https://github.com/sourcefuse/loopback4-authorization/compare/v5.0.9..v5.1.0) January 11, 2023
Welcome to the January 11, 2023 release of loopback4-authorization. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authorization/issues/-70) :- [feat(chore): generate detailed and informative changelog ](https://github.com/sourcefuse/loopback4-authorization/commit/c69eaf575c6b21a23779818c27ad3a4e749aaf6a) was commited on January 10, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Using Customizable npm package to generate changelog
      
      -  GH-70
      
  
  - [](https://github.com/sourcefuse/loopback4-authorization/issues/-68) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authorization/commit/bab60712fa528f2b918106a384f121a5a832444d) was commited on January 10, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - Updated version of the lb4 dependencies to the latest.
      
      -  GH-68
      
  
Clink on the above links to understand the changes in detail.
  ___

## [5.0.9](https://github.com/sourcefuse/loopback4-authorization/compare/v5.0.8...v5.0.9) (2022-12-05)

## [5.0.8](https://github.com/sourcefuse/loopback4-authorization/compare/v5.0.7...v5.0.8) (2022-10-31)

## [5.0.7](https://github.com/sourcefuse/loopback4-authorization/compare/v5.0.6...v5.0.7) (2022-09-08)

## [5.0.6](https://github.com/sourcefuse/loopback4-authorization/compare/v5.0.5...v5.0.6) (2022-06-17)

## [5.0.5](https://github.com/sourcefuse/loopback4-authorization/compare/v5.0.4...v5.0.5) (2022-05-30)


### Bug Fixes

* **core:** remove spec enhancer by default ([#53](https://github.com/sourcefuse/loopback4-authorization/issues/53)) ([b76cfb8](https://github.com/sourcefuse/loopback4-authorization/commit/b76cfb8aa9ecf73c24fe9f003ff1d2896977c759)), closes [#0](https://github.com/sourcefuse/loopback4-authorization/issues/0)
* **provider:** change order of not found check ([#52](https://github.com/sourcefuse/loopback4-authorization/issues/52)) ([3213f6d](https://github.com/sourcefuse/loopback4-authorization/commit/3213f6d4ceab7a2d5d2dc236561dbda3de241ec5)), closes [#51](https://github.com/sourcefuse/loopback4-authorization/issues/51)

## [5.0.4](https://github.com/sourcefuse/loopback4-authorization/compare/v5.0.3...v5.0.4) (2022-05-25)


### Bug Fixes

* **component): fix(component:** fix authorize permission missing in path description ([#41](https://github.com/sourcefuse/loopback4-authorization/issues/41)) ([3df07ce](https://github.com/sourcefuse/loopback4-authorization/commit/3df07ce58ca6d9bc74b048fc29f636d772bc2787)), closes [#40](https://github.com/sourcefuse/loopback4-authorization/issues/40)
* **deps:** remove vulnerabilities ([#47](https://github.com/sourcefuse/loopback4-authorization/issues/47)) ([b62dc5a](https://github.com/sourcefuse/loopback4-authorization/commit/b62dc5ad72485795cd814d37f6588946e2faf1f0)), closes [#46](https://github.com/sourcefuse/loopback4-authorization/issues/46) [#46](https://github.com/sourcefuse/loopback4-authorization/issues/46)
* **provider): fix(provider:** authorization action gives 404 for route not found ([#36](https://github.com/sourcefuse/loopback4-authorization/issues/36)) ([c517c0a](https://github.com/sourcefuse/loopback4-authorization/commit/c517c0adbe156f0ad2389bacce6d7e3de3aeaab4)), closes [#35](https://github.com/sourcefuse/loopback4-authorization/issues/35)