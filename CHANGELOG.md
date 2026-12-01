## v0.22.1 (December 01, 2026)


IMPROVEMENTS:

* ui: Switch Shiki to @shikijs/core with the JS regex engine and only yaml, json, and github-light grammars (~12 MB to 188 KB) [[GH-480](https://github.com/danroux/sk8l-ui/issues/480)]

DEPENDENCIES:

* ci/dependabot: npm:(deps): bump cronstrue from 3.38.0 to 3.43.0 [[GH-477](https://github.com/danroux/sk8l-ui/issues/477)]
* ci/dependabot: npm:(deps): bump rollup from 4.67.4 to 4.68.8 [[GH-483](https://github.com/danroux/sk8l-ui/issues/483)]
* ci/dependabot: npm:(deps-dev): bump @vitejs/plugin-vue from 6.0.10 to 6.0.11 [[GH-468](https://github.com/danroux/sk8l-ui/issues/468)]

## v0.22.0 (November 20, 2026)


ENHANCEMENTS:

* ui: Regenerate Connect TypeScript protobuf stubs and display CronJob container resources and nodeSelector in the Overview sidebar [[GH-472](https://github.com/danroux/sk8l-ui/issues/472)]

BUG FIXES:

* ui: Guard unscheduled Pods with empty containerStatuses and surface Unschedulable status and messages on Pod, Job, and CronJob rows, Overview, ProgressBar, and JobCounter [[GH-472](https://github.com/danroux/sk8l-ui/issues/472)]

DEPENDENCIES:

* ci/dependabot: docker:(deps): bump cypress/included from 16.2.1 to 16.3.0 [[GH-466](https://github.com/danroux/sk8l-ui/issues/466)]
* ci/dependabot: npm:(deps): bump shiki from 4.5.0 to 4.6.0 [[GH-467](https://github.com/danroux/sk8l-ui/issues/467)]
* ci/dependabot: npm:(deps): bump vue-router from 5.4.0 to 5.5.0 [[GH-470](https://github.com/danroux/sk8l-ui/issues/470)]
* ci/dependabot: npm:(deps-dev): bump eslint from 10.13.0 to 10.14.0 [[GH-464](https://github.com/danroux/sk8l-ui/issues/464)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vue from 10.9.0 to 10.12.1 [[GH-471](https://github.com/danroux/sk8l-ui/issues/471)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vuejs-accessibility from 2.5.0 to 2.6.3 [[GH-443](https://github.com/danroux/sk8l-ui/issues/443)]
* ci/dependabot: npm:(deps-dev): bump vue-eslint-parser from 10.4.0 to 10.4.2 [[GH-463](https://github.com/danroux/sk8l-ui/issues/463)]

## v0.21.0 (November 07, 2026)


IMPROVEMENTS:

* docker: Migrate dev Dockerfile to node:22-bookworm-slim [[GH-447](https://github.com/danroux/sk8l-ui/issues/447)]
* js/deps: Remove legacy gRPC/CommonJS packages and move ConnectRPC runtime to dependencies [[GH-453](https://github.com/danroux/sk8l-ui/issues/453)]

DEPENDENCIES:

* ci/dependabot: npm:(deps): bump @connectrpc/connect-web from 2.1.1 to 2.3.0 [[GH-455](https://github.com/danroux/sk8l-ui/issues/455)]
* ci/dependabot: npm:(deps): bump @primer/octicons from 19.25.0 to 19.42.0 [[GH-452](https://github.com/danroux/sk8l-ui/issues/452)]
* ci/dependabot: npm:(deps): bump cronstrue from 3.32.0 to 3.38.0 [[GH-433](https://github.com/danroux/sk8l-ui/issues/433)]
* ci/dependabot: npm:(deps): bump happy-dom from 20.9.0 to 21.0.4 [[GH-442](https://github.com/danroux/sk8l-ui/issues/442)]
* ci/dependabot: npm:(deps): bump rollup from 4.60.3 to 4.67.4 [[GH-445](https://github.com/danroux/sk8l-ui/issues/445)]
* ci/dependabot: npm:(deps): bump shiki from 4.0.2 to 4.5.0 [[GH-428](https://github.com/danroux/sk8l-ui/issues/428)]
* ci/dependabot: npm:(deps): bump vitest from 4.1.5 to 5.0.5 [[GH-437](https://github.com/danroux/sk8l-ui/issues/437)]
* ci/dependabot: npm:(deps): bump vue from 3.5.33 to 3.5.44 [[GH-450](https://github.com/danroux/sk8l-ui/issues/450)]
* ci/dependabot: npm:(deps): bump vue-router from 5.0.6 to 5.4.0 [[GH-454](https://github.com/danroux/sk8l-ui/issues/454)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 2.15.0 to 2.16.0 [[GH-434](https://github.com/danroux/sk8l-ui/issues/434)]
* ci/dependabot: npm:(deps-dev): bump @connectrpc/connect from 2.2.0 to 2.3.0 [[GH-439](https://github.com/danroux/sk8l-ui/issues/439)]
* ci/dependabot: npm:(deps-dev): bump @vue/test-utils from 2.4.10 to 2.5.1 [[GH-446](https://github.com/danroux/sk8l-ui/issues/446)]
* ci/dependabot: npm:(deps-dev): bump vue-tsc from 3.2.8 to 3.3.14 [[GH-436](https://github.com/danroux/sk8l-ui/issues/436)]

## v0.20.0 (October 26, 2026)


ENHANCEMENTS:

* ci/dependabot: docker:(deps): bump cypress/included from 16.1.0 to 16.1.1 [[GH-409](https://github.com/danroux/sk8l-ui/issues/409)]
* ci/dependabot: gha:(deps): bump actions/download-artifact from 4 to 7 [[GH-410](https://github.com/danroux/sk8l-ui/issues/410)]
* ci/dependabot: gha:(deps): bump actions/upload-artifact from 4 to 6 [[GH-411](https://github.com/danroux/sk8l-ui/issues/411)]
* ci/dependabot: gha:(deps): bump azure/setup-helm from 4.3.1 to 5.0.1 [[GH-396](https://github.com/danroux/sk8l-ui/issues/396)]
* ci/dependabot: gha:(deps): bump docker/build-push-action from 6.16.0 to 7.4.0 [[GH-388](https://github.com/danroux/sk8l-ui/issues/388)]
* ci/dependabot: gha:(deps): bump docker/login-action from 3.5.0 to 4.6.0 [[GH-392](https://github.com/danroux/sk8l-ui/issues/392)]
* ci/dependabot: gha:(deps): bump helm/kind-action from 1.14.0 to 1.15.0 [[GH-391](https://github.com/danroux/sk8l-ui/issues/391)]
* ci: Automate release preparation workflow and changelog generation [[GH-420](https://github.com/danroux/sk8l-ui/issues/420)]

IMPROVEMENTS:

* docker: Optimize production build stage with node:22-bookworm-slim and yarn cache mount [[GH-417](https://github.com/danroux/sk8l-ui/issues/417)]

BUG FIXES:

* ci/k8s: Prevent webhook connection refused race condition when applying trust bundle in setup-certs [[GH-419](https://github.com/danroux/sk8l-ui/issues/419)]
* js/vue: Render active jobs at the top of Jobs list and order by newest first [[GH-418](https://github.com/danroux/sk8l-ui/issues/418)]

DEPENDENCIES:

* ci/dependabot: gha:(deps): bump actions/checkout from 4 to 7 [[GH-394](https://github.com/danroux/sk8l-ui/issues/394)]
* ci/dependabot: gha:(deps): bump docker/setup-buildx-action from 3.11.0 to 4.4.1 [[GH-395](https://github.com/danroux/sk8l-ui/issues/395)]
* ci/dependabot: npm:(deps): bump @vitest/coverage-v8 from 4.1.5 to 5.0.5 [[GH-414](https://github.com/danroux/sk8l-ui/issues/414)]
* ci/dependabot: npm:(deps): bump cronstrue from 3.14.0 to 3.32.0 [[GH-406](https://github.com/danroux/sk8l-ui/issues/406)]
* ci/dependabot: npm:(deps-dev): bump @types/luxon from 3.7.1 to 3.7.6 [[GH-393](https://github.com/danroux/sk8l-ui/issues/393)]
* ci/dependabot: npm:(deps-dev): bump @vitejs/plugin-vue from 6.0.6 to 6.0.10 [[GH-401](https://github.com/danroux/sk8l-ui/issues/401)]
* ci/dependabot: npm:(deps-dev): bump @vue/eslint-config-typescript from 14.7.0 to 14.9.0 [[GH-399](https://github.com/danroux/sk8l-ui/issues/399)]
* ci/dependabot: npm:(deps-dev): bump eslint from 10.3.0 to 10.13.0 [[GH-415](https://github.com/danroux/sk8l-ui/issues/415)]

## v0.19.0 (October 16, 2026)

ENHANCEMENTS:

* ci/dependabot: docker:(deps): bump cypress/included from 14.3.2 to 14.4.0 [[GH-289](https://github.com/danroux/sk8l-ui/issues/289)]
* ci/dependabot: docker:(deps): bump cypress/included from 14.4.0 to 14.4.1 [[GH-291](https://github.com/danroux/sk8l-ui/issues/291)]
* ci/dependabot: docker:(deps): bump cypress/included from 14.4.1 to 16.1.0 [[GH-386](https://github.com/danroux/sk8l-ui/issues/386)]
* ci/dependabot: docker:(deps): bump devcontainers/typescript-node from 1-22-bookworm to 2-20-bookworm [[GH-293](https://github.com/danroux/sk8l-ui/issues/293)]
* ci/dependabot: docker:(deps): bump devcontainers/typescript-node from 4-24-bookworm to 5-26-bookworm [[GH-387](https://github.com/danroux/sk8l-ui/issues/387)]
* ci/dependabot: docker:(deps): bump node base images in Dockerfile and Dockerfile.connect [[GH-402](https://github.com/danroux/sk8l-ui/issues/402)]
* ci/dependabot: docker:(deps): bump node from 22.14.0-bookworm-slim to 24.0.0-bookworm-slim [[GH-288](https://github.com/danroux/sk8l-ui/issues/288)]
* ci/dependabot: gha:(deps): bump actions/checkout from 4.2.2 to 5.0.0 [[GH-295](https://github.com/danroux/sk8l-ui/issues/295)]
* ci/dependabot: gha:(deps): bump actions/setup-node from 4 to 6 [[GH-297](https://github.com/danroux/sk8l-ui/issues/297)]
* ci/dependabot: gha:(deps): bump actions/setup-node from 6 to 7 [[GH-390](https://github.com/danroux/sk8l-ui/issues/390)]
* ci/dependabot: gha:(deps): bump actions/upload-artifact from 4 to 5 [[GH-298](https://github.com/danroux/sk8l-ui/issues/298)]
* ci/dependabot: gha:(deps): bump azure/setup-helm from 4.3.0 to 4.3.1 [[GH-296](https://github.com/danroux/sk8l-ui/issues/296)]
* ci/dependabot: gha:(deps): bump docker/build-push-action from 6.15.0 to 6.16.0 [[GH-276](https://github.com/danroux/sk8l-ui/issues/276)]
* ci/dependabot: gha:(deps): bump docker/login-action from 3.4.0 to 3.5.0 [[GH-294](https://github.com/danroux/sk8l-ui/issues/294)]
* ci/dependabot: gha:(deps): bump docker/setup-buildx-action from 3.10.0 to 3.11.0 [[GH-292](https://github.com/danroux/sk8l-ui/issues/292)]
* ci/dependabot: npm:(deps): bump @grpc/grpc-js from 1.13.3 to 1.14.3 [[GH-316](https://github.com/danroux/sk8l-ui/issues/316)]
* ci/dependabot: npm:(deps): bump @grpc/grpc-js from 1.14.3 to 1.14.5 [[GH-405](https://github.com/danroux/sk8l-ui/issues/405)]
* ci/dependabot: npm:(deps): bump @primer/octicons from 19.15.1 to 19.22.0 [[GH-315](https://github.com/danroux/sk8l-ui/issues/315)]
* ci/dependabot: npm:(deps): bump @primer/octicons from 19.23.1 to 19.25.0 [[GH-326](https://github.com/danroux/sk8l-ui/issues/326)]
* ci/dependabot: npm:(deps): bump @vitest/coverage-v8 from 3.1.2 to 3.1.3 [[GH-286](https://github.com/danroux/sk8l-ui/issues/286)]
* ci/dependabot: npm:(deps): bump @vitest/coverage-v8 from 4.0.18 to 4.1.0 [[GH-320](https://github.com/danroux/sk8l-ui/issues/320)]
* ci/dependabot: npm:(deps): bump @vitest/coverage-v8 from 4.1.0 to 4.1.1 [[GH-331](https://github.com/danroux/sk8l-ui/issues/331)]
* ci/dependabot: npm:(deps): bump @vitest/coverage-v8 from 4.1.2 to 4.1.3 [[GH-340](https://github.com/danroux/sk8l-ui/issues/340)]
* ci/dependabot: npm:(deps): bump @vitest/coverage-v8 from 4.1.4 to 4.1.5 [[GH-350](https://github.com/danroux/sk8l-ui/issues/350)]
* ci/dependabot: npm:(deps): bump cronstrue from 2.59.0 to 2.60.0 [[GH-282](https://github.com/danroux/sk8l-ui/issues/282)]
* ci/dependabot: npm:(deps): bump cronstrue from 3.13.0 to 3.14.0 [[GH-327](https://github.com/danroux/sk8l-ui/issues/327)]
* ci/dependabot: npm:(deps): bump google-protobuf from 3.21.4 to 4.0.2 [[GH-322](https://github.com/danroux/sk8l-ui/issues/322)]
* ci/dependabot: npm:(deps): bump grpc-web from 1.5.0 to 2.0.2 [[GH-307](https://github.com/danroux/sk8l-ui/issues/307)]
* ci/dependabot: npm:(deps): bump happy-dom from 17.4.4 to 20.8.3 [[GH-283](https://github.com/danroux/sk8l-ui/issues/283)]
* ci/dependabot: npm:(deps): bump happy-dom from 20.8.3 to 20.8.4 [[GH-325](https://github.com/danroux/sk8l-ui/issues/325)]
* ci/dependabot: npm:(deps): bump happy-dom from 20.8.4 to 20.8.9 [[GH-334](https://github.com/danroux/sk8l-ui/issues/334)]
* ci/dependabot: npm:(deps): bump happy-dom from 20.8.9 to 20.9.0 [[GH-344](https://github.com/danroux/sk8l-ui/issues/344)]
* ci/dependabot: npm:(deps): bump luxon from 3.6.1 to 3.7.2 [[GH-303](https://github.com/danroux/sk8l-ui/issues/303)]
* ci/dependabot: npm:(deps): bump rollup from 4.40.0 to 4.40.1 [[GH-279](https://github.com/danroux/sk8l-ui/issues/279)]
* ci/dependabot: npm:(deps): bump rollup from 4.40.0 to 4.59.0 [[GH-312](https://github.com/danroux/sk8l-ui/issues/312)]
* ci/dependabot: npm:(deps): bump rollup from 4.59.0 to 4.60.1 [[GH-329](https://github.com/danroux/sk8l-ui/issues/329)]
* ci/dependabot: npm:(deps): bump rollup from 4.59.0 to 4.60.1 [[GH-341](https://github.com/danroux/sk8l-ui/issues/341)]
* ci/dependabot: npm:(deps): bump rollup from 4.60.1 to 4.60.2 [[GH-347](https://github.com/danroux/sk8l-ui/issues/347)]
* ci/dependabot: npm:(deps): bump rollup from 4.60.2 to 4.60.3 [[GH-361](https://github.com/danroux/sk8l-ui/issues/361)]
* ci/dependabot: npm:(deps): bump vitest from 3.1.2 to 4.0.18 [[GH-300](https://github.com/danroux/sk8l-ui/issues/300)]
* ci/dependabot: npm:(deps): bump vitest from 4.0.18 to 4.1.0 [[GH-323](https://github.com/danroux/sk8l-ui/issues/323)]
* ci/dependabot: npm:(deps): bump vitest from 4.1.0 to 4.1.1 [[GH-330](https://github.com/danroux/sk8l-ui/issues/330)]
* ci/dependabot: npm:(deps): bump vitest from 4.1.2 to 4.1.3 [[GH-339](https://github.com/danroux/sk8l-ui/issues/339)]
* ci/dependabot: npm:(deps): bump vitest from 4.1.4 to 4.1.5 [[GH-351](https://github.com/danroux/sk8l-ui/issues/351)]
* ci/dependabot: npm:(deps): bump vue from 3.5.13 to 3.5.30 [[GH-308](https://github.com/danroux/sk8l-ui/issues/308)]
* ci/dependabot: npm:(deps): bump vue from 3.5.30 to 3.5.31 [[GH-333](https://github.com/danroux/sk8l-ui/issues/333)]
* ci/dependabot: npm:(deps): bump vue from 3.5.31 to 3.5.32 [[GH-337](https://github.com/danroux/sk8l-ui/issues/337)]
* ci/dependabot: npm:(deps): bump vue from 3.5.32 to 3.5.33 [[GH-354](https://github.com/danroux/sk8l-ui/issues/354)]
* ci/dependabot: npm:(deps): bump vue-router from 4.5.0 to 4.5.1 [[GH-277](https://github.com/danroux/sk8l-ui/issues/277)]
* ci/dependabot: npm:(deps): bump vue-router from 5.0.3 to 5.0.4 [[GH-328](https://github.com/danroux/sk8l-ui/issues/328)]
* ci/dependabot: npm:(deps): bump vue-router from 5.0.4 to 5.0.6 [[GH-352](https://github.com/danroux/sk8l-ui/issues/352)]
* ci/dependabot: npm:(deps-dev): bump @babel/core from 7.26.10 to 7.27.1 [[GH-281](https://github.com/danroux/sk8l-ui/issues/281)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 2.11.0 to 2.12.0 [[GH-357](https://github.com/danroux/sk8l-ui/issues/357)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 2.12.0 to 2.15.0 [[GH-398](https://github.com/danroux/sk8l-ui/issues/398)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 2.2.5 to 2.3.0 [[GH-287](https://github.com/danroux/sk8l-ui/issues/287)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 2.3.0 to 2.11.0 [[GH-306](https://github.com/danroux/sk8l-ui/issues/306)]
* ci/dependabot: npm:(deps-dev): bump @connectrpc/connect from 2.0.2 to 2.1.1 [[GH-301](https://github.com/danroux/sk8l-ui/issues/301)]
* ci/dependabot: npm:(deps-dev): bump @connectrpc/connect from 2.1.1 to 2.2.0 [[GH-389](https://github.com/danroux/sk8l-ui/issues/389)]
* ci/dependabot: npm:(deps-dev): bump @connectrpc/connect-web from 2.0.2 to 2.1.1 [[GH-302](https://github.com/danroux/sk8l-ui/issues/302)]
* ci/dependabot: npm:(deps-dev): bump @types/node from 25.5.2 to 25.6.0 [[GH-345](https://github.com/danroux/sk8l-ui/issues/345)]
* ci/dependabot: npm:(deps-dev): bump @vitejs/plugin-vue from 5.2.3 to 6.0.4 [[GH-299](https://github.com/danroux/sk8l-ui/issues/299)]
* ci/dependabot: npm:(deps-dev): bump @vitejs/plugin-vue from 6.0.4 to 6.0.5 [[GH-321](https://github.com/danroux/sk8l-ui/issues/321)]
* ci/dependabot: npm:(deps-dev): bump @vitejs/plugin-vue from 6.0.5 to 6.0.6 [[GH-343](https://github.com/danroux/sk8l-ui/issues/343)]
* ci/dependabot: npm:(deps-dev): bump @vue/test-utils from 2.4.6 to 2.4.9 [[GH-356](https://github.com/danroux/sk8l-ui/issues/356)]
* ci/dependabot: npm:(deps-dev): bump @vue/test-utils from 2.4.9 to 2.4.10 [[GH-358](https://github.com/danroux/sk8l-ui/issues/358)]
* ci/dependabot: npm:(deps-dev): bump babel-jest from 29.7.0 to 30.2.0 [[GH-304](https://github.com/danroux/sk8l-ui/issues/304)]
* ci/dependabot: npm:(deps-dev): bump eslint from 10.0.3 to 10.1.0 [[GH-332](https://github.com/danroux/sk8l-ui/issues/332)]
* ci/dependabot: npm:(deps-dev): bump eslint from 10.1.0 to 10.2.0 [[GH-338](https://github.com/danroux/sk8l-ui/issues/338)]
* ci/dependabot: npm:(deps-dev): bump eslint from 10.2.0 to 10.2.1 [[GH-348](https://github.com/danroux/sk8l-ui/issues/348)]
* ci/dependabot: npm:(deps-dev): bump eslint from 10.2.1 to 10.3.0 [[GH-359](https://github.com/danroux/sk8l-ui/issues/359)]
* ci/dependabot: npm:(deps-dev): bump eslint from 9.26.0 to 10.0.3 [[GH-310](https://github.com/danroux/sk8l-ui/issues/310)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-import from 2.31.0 to 2.32.0 [[GH-314](https://github.com/danroux/sk8l-ui/issues/314)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vue from 10.0.0 to 10.8.0 [[GH-280](https://github.com/danroux/sk8l-ui/issues/280)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vue from 10.8.0 to 10.9.0 [[GH-353](https://github.com/danroux/sk8l-ui/issues/353)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vuejs-accessibility from 2.4.1 to 2.5.0 [[GH-305](https://github.com/danroux/sk8l-ui/issues/305)]
* ci/dependabot: npm:(deps-dev): bump jest from 29.7.0 to 30.3.0 [[GH-313](https://github.com/danroux/sk8l-ui/issues/313)]
* ci/dependabot: npm:(deps-dev): bump sass from 1.86.3 to 1.97.3 [[GH-271](https://github.com/danroux/sk8l-ui/issues/271)]
* ci/dependabot: npm:(deps-dev): bump sass from 1.97.3 to 1.98.0 [[GH-319](https://github.com/danroux/sk8l-ui/issues/319)]
* ci/dependabot: npm:(deps-dev): bump sass from 1.98.0 to 1.99.0 [[GH-336](https://github.com/danroux/sk8l-ui/issues/336)]
* ci/dependabot: npm:(deps-dev): bump typescript from 6.0.2 to 6.0.3 [[GH-346](https://github.com/danroux/sk8l-ui/issues/346)]
* ci/dependabot: npm:(deps-dev): bump vite from 6.3.2 to 7.3.1 [[GH-275](https://github.com/danroux/sk8l-ui/issues/275)]
* ci/dependabot: npm:(deps-dev): bump vue-eslint-parser from 10.1.3 to 10.4.0 [[GH-311](https://github.com/danroux/sk8l-ui/issues/311)]
* ci/dependabot: npm:(deps-dev): bump vue-tsc from 3.2.6 to 3.2.7 [[GH-349](https://github.com/danroux/sk8l-ui/issues/349)]
* ci/dependabot: npm:(deps-dev): bump vue-tsc from 3.2.7 to 3.2.8 [[GH-360](https://github.com/danroux/sk8l-ui/issues/360)]
* ci: Add on-demand preview environment workflow deploying ephemeral namespaces via ArgoCD [[GH-412](https://github.com/danroux/sk8l-ui/issues/412)]
* deps/k8s: update k8s/kind versions to test against [[GH-355](https://github.com/danroux/sk8l-ui/issues/355)]
* js/vue: Add YAML/JSON syntax highlighting and escape-to-close for modals [[GH-385](https://github.com/danroux/sk8l-ui/issues/385)]

IMPROVEMENTS:

* ci: Streamline changelog workflow into single idempotent job [[GH-413](https://github.com/danroux/sk8l-ui/issues/413)]
* docker: Switch deps to alpine/remove extra yarn install/add yarn cache mount [[GH-318](https://github.com/danroux/sk8l-ui/issues/318)]
* pb: Regenerate ts protos without k8s imports (protoc-gen-es v2.11.0) [[GH-309](https://github.com/danroux/sk8l-ui/issues/309)]

BUG FIXES:

* ci/k8s: Replace broken engineerd/setup-kind action with helm/kind-action [[GH-383](https://github.com/danroux/sk8l-ui/issues/383)]
* js: Cancel active gRPC streams and clean up lifecycle hooks on navigation [[GH-384](https://github.com/danroux/sk8l-ui/issues/384)]

  Fix connection leaks when navigating between views that caused browser socket exhaustion (HTTP/1.1 6-connection limit) and stalled subsequent requests:
  - Add `:key="$route.fullPath"` to `<router-view>` in App.vue to ensure proper teardown and remounting on route/parameter updates
  - Implement safe `cancelStream()` and invoke it in both `beforeRouteLeave` and `beforeUnmount` hooks across HomeView, CronJob, JobListView, and JobPodListView
  - Unregister `beforeunload` window event listeners on component unmount
  - Filter out `Code.Canceled` Connect errors during navigation teardown
* proto: replace spec.jobTemplate references with CronJobSpecResponse fields [[GH-317](https://github.com/danroux/sk8l-ui/issues/317)]

DEPENDENCIES:

* ci/dependabot: npm:(deps): bump google-protobuf from 4.0.2 to 4.0.3 [[GH-407](https://github.com/danroux/sk8l-ui/issues/407)]
* ci/dependabot: npm:(deps): bump grpc-web from 2.0.2 to 2.1.1 [[GH-408](https://github.com/danroux/sk8l-ui/issues/408)]

## v0.18.0 (May 19, 2025)

ENHANCEMENTS:

* ci/dependabot: docker:(deps): bump cypress/included from 14.3.0 to 14.3.1 [[GH-269](https://github.com/danroux/sk8l-ui/issues/269)]
* ci/dependabot: docker:(deps): bump cypress/included from 14.3.1 to 14.3.2 [[GH-274](https://github.com/danroux/sk8l-ui/issues/274)]
* ci/dependabot: gha:(deps): bump engineerd/setup-kind from 0.5.0 to 0.6.2 [[GH-222](https://github.com/danroux/sk8l-ui/issues/222)]
* ci/dependabot: npm:(deps): bump @primer/octicons from 19.10.0 to 19.15.1 [[GH-241](https://github.com/danroux/sk8l-ui/issues/241)]
* ci/dependabot: npm:(deps): bump rollup from 4.39.0 to 4.40.0 [[GH-266](https://github.com/danroux/sk8l-ui/issues/266)]
* ci/dependabot: npm:(deps-dev): bump eslint from 9.24.0 to 9.25.0 [[GH-270](https://github.com/danroux/sk8l-ui/issues/270)]
* ci/dependabot: npm:(deps-dev): bump eslint from 9.25.0 to 9.25.1 [[GH-272](https://github.com/danroux/sk8l-ui/issues/272)]
* ci/dependabot: npm:(deps-dev): bump eslint from 9.25.1 to 9.26.0 [[GH-284](https://github.com/danroux/sk8l-ui/issues/284)]
* ci/dependabot: npm:(deps-dev): bump vite from 6.2.6 to 6.3.0 [[GH-265](https://github.com/danroux/sk8l-ui/issues/265)]
* ci/k8s: Increase kind version, update supported versions and test against them.

    * Add support && tests for k8s v1.30.4 && v1.31.0
    * Removed tests && end our support for no longer supported k8s versions
      - v1.26.x
      - v1.27.x
      - v1.28.x
    * kind: Add networkPolicy:false to sk8l-values. kind v0.24.0 ships with Out-of-the-box support for network policy via sigs.k8s.io/kube-network-policies.
    * Update README.md [[GH-273](https://github.com/danroux/sk8l-ui/issues/273)]
* js/vue.js: Improve status display for jobs with sidecars containers && setup vitest [[GH-278](https://github.com/danroux/sk8l-ui/issues/278)]

BUG FIXES:

* js: Fix typo in DashboardAnnotationsModal#getDashboardAnnotations [[GH-285](https://github.com/danroux/sk8l-ui/issues/285)]

## v0.17.0 (April 16, 2025)

ENHANCEMENTS:

* ci/dependabot: npm:(deps): bump @grpc/grpc-js from 1.13.2 to 1.13.3 [[GH-259](https://github.com/danroux/sk8l-ui/issues/259)]
* ci/dependabot: npm:(deps): bump google-protobuf from 3.21.2 to 3.21.4 [[GH-244](https://github.com/danroux/sk8l-ui/issues/244)]
* ci/dependabot: npm:(deps): bump rollup from 4.39.0 to 4.40.0 [[GH-262](https://github.com/danroux/sk8l-ui/issues/262)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 1.10.0 to 2.2.5 [[GH-249](https://github.com/danroux/sk8l-ui/issues/249)]
* ci/dependabot: npm:(deps-dev): bump @connectrpc/connect from 1.4.0 to 2.0.2 [[GH-250](https://github.com/danroux/sk8l-ui/issues/250)]
* ci/dependabot: npm:(deps-dev): bump vite from 6.2.5 to 6.2.6 [[GH-257](https://github.com/danroux/sk8l-ui/issues/257)]
* npm:(deps): Upgrade protobuf to v2.2.5(pr#250), upgrade connect to v2.0.2(pr#249), protobuf files and application code accordingly [[GH-261](https://github.com/danroux/sk8l-ui/issues/261)]

BUG FIXES:

* StatusProp: Fix API changes for ContainerState && ContainerStatus after upgrading to Protobuf-ES/Connect 2.0

Add new smoke tests to cover what got broken.

Pin version of npm packages in Dockerfile.connect used for code generation:

- bufbuild/buf@^1.52.1
- bufbuild/protoc-gen-es@^2.2.5
- connectrpc/connect@^2.0.2
- bufbuild/protobuf@^2.2.5 [[GH-263](https://github.com/danroux/sk8l-ui/issues/263)]

## v0.16.0 (April 10, 2025)

ENHANCEMENTS:

* ci/dependabot: docker:(deps): bump cypress/included from 13.12.0 to 14.3.0 [[GH-215](https://github.com/danroux/sk8l-ui/issues/215)]
* ci/dependabot: docker:(deps): bump devcontainers/typescript-node from 20 to 22 [[GH-234](https://github.com/danroux/sk8l-ui/issues/234)]
* ci/dependabot: npm:(deps): bump @grpc/grpc-js from 1.10.9 to 1.13.2 [[GH-227](https://github.com/danroux/sk8l-ui/issues/227)]
* ci/dependabot: npm:(deps): bump cronstrue from 2.50.0 to 2.57.0 [[GH-247](https://github.com/danroux/sk8l-ui/issues/247)]
* ci/dependabot: npm:(deps): bump luxon from 3.4.4 to 3.6.1 [[GH-252](https://github.com/danroux/sk8l-ui/issues/252)]
* ci/dependabot: npm:(deps): bump rollup from 4.18.0 to 4.38.0 [[GH-235](https://github.com/danroux/sk8l-ui/issues/235)]
* ci/dependabot: npm:(deps): bump rollup from 4.18.0 to 4.39.0 [[GH-253](https://github.com/danroux/sk8l-ui/issues/253)]
* ci/dependabot: npm:(deps): bump vue from 3.4.29 to 3.5.13 [[GH-232](https://github.com/danroux/sk8l-ui/issues/232)]
* ci/dependabot: npm:(deps): bump vue-router from 4.3.3 to 4.5.0 [[GH-228](https://github.com/danroux/sk8l-ui/issues/228)]
* ci/dependabot: npm:(deps-dev): bump @babel/core from 7.24.7 to 7.26.10 [[GH-226](https://github.com/danroux/sk8l-ui/issues/226)]
* ci/dependabot: npm:(deps-dev): bump @vitejs/plugin-vue from 5.0.5 to 5.2.3 [[GH-248](https://github.com/danroux/sk8l-ui/issues/248)]
* ci/dependabot: npm:(deps-dev): bump eslint from 9.5.0 to 9.23.0 [[GH-233](https://github.com/danroux/sk8l-ui/issues/233)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-import from 2.29.1 to 2.31.0 [[GH-243](https://github.com/danroux/sk8l-ui/issues/243)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vue from 9.26.0 to 10.0.0 [[GH-229](https://github.com/danroux/sk8l-ui/issues/229)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vuejs-accessibility from 2.3.0 to 2.4.1 [[GH-154](https://github.com/danroux/sk8l-ui/issues/154)]
* ci/dependabot: npm:(deps-dev): bump sass from 1.77.6 to 1.86.0 [[GH-230](https://github.com/danroux/sk8l-ui/issues/230)]
* ci/dependabot: npm:(deps-dev): bump sass from 1.86.2 to 1.86.3 [[GH-254](https://github.com/danroux/sk8l-ui/issues/254)]
* ci/dependabot: npm:(deps-dev): bump vite from 5.3.1 to 6.2.4 [[GH-236](https://github.com/danroux/sk8l-ui/issues/236)]

IMPROVEMENTS:

* Docker: Reference typescript node image with semver [[GH-239](https://github.com/danroux/sk8l-ui/issues/239)]
* Docker: Update to node v22.14.0 in Dockerfile [[GH-240](https://github.com/danroux/sk8l-ui/issues/240)]
* Docker: Use node images with alpine for dev release on Dockerfile

Do this to simplify Dockerfile [[GH-238](https://github.com/danroux/sk8l-ui/issues/238)]
* npm/deps: Add missing dependencies [[GH-255](https://github.com/danroux/sk8l-ui/issues/255)]

## v0.15.0 (April 01, 2025)

ENHANCEMENTS:

* ci/dependabot: gha:(deps): bump actions/checkout from 4.1.7 to 4.2.2 [[GH-224](https://github.com/danroux/sk8l-ui/issues/224)]
* ci/dependabot: gha:(deps): bump azure/setup-helm from 4.2.0 to 4.3.0 [[GH-221](https://github.com/danroux/sk8l-ui/issues/221)]
* ci/dependabot: gha:(deps): bump docker/build-push-action from 6.0.2 to 6.15.0 [[GH-219](https://github.com/danroux/sk8l-ui/issues/219)]
* ci/dependabot: gha:(deps): bump docker/login-action from 3.2.0 to 3.3.0 [[GH-150](https://github.com/danroux/sk8l-ui/issues/150)]
* ci/dependabot: gha:(deps): bump docker/login-action from 3.3.0 to 3.4.0 [[GH-220](https://github.com/danroux/sk8l-ui/issues/220)]
* ci/dependabot: gha:(deps): bump docker/setup-buildx-action from 3.3.0 to 3.10.0 [[GH-223](https://github.com/danroux/sk8l-ui/issues/223)]

IMPROVEMENTS:

* Docker: Improve multiarch(amd64,arm64) image building process for pre/production [[GH-214](https://github.com/danroux/sk8l-ui/issues/214)]

## v0.14.0 (June 21, 2024)

ENHANCEMENTS:

* Docker: Build Docker images for multi-platforms: linux/amd64,linux/arm{64,v8} [[GH-93](https://github.com/danroux/sk8l-ui/issues/93)]
* ci/dependabot: docker:(deps): bump alpine from 3.19 to 3.20 [[GH-80](https://github.com/danroux/sk8l-ui/issues/80)]
* ci/dependabot: docker:(deps): bump cypress/included from 13.11.0 to 13.12.0 [[GH-106](https://github.com/danroux/sk8l-ui/issues/106)]
* ci/dependabot: docker:(deps): bump cypress/included from 13.9.0 to 13.11.0 [[GH-91](https://github.com/danroux/sk8l-ui/issues/91)]
* ci/dependabot: docker:(deps): bump node from 22.1.0-bookworm-slim to 22.2.0-bookworm-slim [[GH-74](https://github.com/danroux/sk8l-ui/issues/74)]
* ci/dependabot: docker:(deps): bump node from 22.2.0-bookworm-slim to 22.3.0-bookworm-slim [[GH-98](https://github.com/danroux/sk8l-ui/issues/98)]
* ci/dependabot: gha:(deps): bump actions/checkout from 4.1.4 to 4.1.7 [[GH-99](https://github.com/danroux/sk8l-ui/issues/99)]
* ci/dependabot: gha:(deps): bump docker/build-push-action from 5.3.0 to 6.0.2 [[GH-109](https://github.com/danroux/sk8l-ui/issues/109)]
* ci/dependabot: gha:(deps): bump docker/login-action from 3.1.0 to 3.2.0 [[GH-82](https://github.com/danroux/sk8l-ui/issues/82)]
* ci/dependabot: npm:(deps): bump @achrinza/node-ipc from 10.1.10 to 10.1.11 [[GH-83](https://github.com/danroux/sk8l-ui/issues/83)]
* ci/dependabot: npm:(deps): bump @grpc/grpc-js from 1.10.7 to 1.10.8 [[GH-75](https://github.com/danroux/sk8l-ui/issues/75)]
* ci/dependabot: npm:(deps): bump @grpc/grpc-js from 1.10.8 to 1.10.9 [[GH-96](https://github.com/danroux/sk8l-ui/issues/96)]
* ci/dependabot: npm:(deps): bump @primer/octicons from 19.8.0 to 19.10.0 [[GH-108](https://github.com/danroux/sk8l-ui/issues/108)]
* ci/dependabot: npm:(deps): bump vue from 3.4.27 to 3.4.29 [[GH-103](https://github.com/danroux/sk8l-ui/issues/103)]
* ci/dependabot: npm:(deps): bump vue-router from 4.3.2 to 4.3.3 [[GH-95](https://github.com/danroux/sk8l-ui/issues/95)]
* ci/dependabot: npm:(deps-dev): bump @babel/core from 7.23.9 to 7.24.7 [[GH-90](https://github.com/danroux/sk8l-ui/issues/90)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 1.9.0 to 1.10.0 [[GH-86](https://github.com/danroux/sk8l-ui/issues/86)]
* ci/dependabot: npm:(deps-dev): bump @vitejs/plugin-vue from 5.0.4 to 5.0.5 [[GH-88](https://github.com/danroux/sk8l-ui/issues/88)]
* ci/dependabot: npm:(deps-dev): bump eslint from 9.2.0 to 9.5.0 [[GH-102](https://github.com/danroux/sk8l-ui/issues/102)]
* ci/dependabot: npm:(deps-dev): bump sass from 1.70.0 to 1.77.6 [[GH-105](https://github.com/danroux/sk8l-ui/issues/105)]
* ci/dependabot: npm:(deps-dev): bump vite from 5.2.11 to 5.3.1 [[GH-101](https://github.com/danroux/sk8l-ui/issues/101)]

DEPENDENCIES:

* yarn: Update to version 4.2.2 on package.json#packageManager [[GH-93](https://github.com/danroux/sk8l-ui/issues/93)]

NOTES:

* yarn: Set specific resolutions on package.json for rollup/wasm-node && typescript@4.9.5

- https://github.com/rollup/rollup/issues/5194 Failed to run on arm platforms #5194 [[GH-93](https://github.com/danroux/sk8l-ui/issues/93)]
* yarn: Set supportedArchitectures to `arm64`, `x64` and os to linux on .yarnrc.yml

- https://nodejs.org/docs/latest-v20.x/api/process.html#processarch [[GH-93](https://github.com/danroux/sk8l-ui/issues/93)]

## v0.13.0 (May 16, 2024)

ENHANCEMENTS:

* ci/dependabot: docker:(deps): bump cypress/included from 13.8.1 to 13.9.0[[GH-67](https://github.com/danroux/sk8l-ui/issues/67)]
* ci/dependabot: npm deps:(deps-dev): bump @vue/vue3-jest from 27.0.0 to 29.2.6 [[GH-21](https://github.com/danroux/sk8l-ui/issues/21)]
* ci/dependabot: npm deps:(deps-dev): bump eslint-plugin-vuejs-accessibility from 1.2.0 to 2.3.0 [[GH-39](https://github.com/danroux/sk8l-ui/issues/39)]
* ci/dependabot: npm:(deps): bump @grpc/grpc-js from 1.10.6 to 1.10.7[[GH-68](https://github.com/danroux/sk8l-ui/issues/68)]
* ci/dependabot: npm:(deps): bump cronstrue from 2.49.0 to 2.50.0 [[GH-71](https://github.com/danroux/sk8l-ui/issues/71)]
* ci/dependabot: npm:(deps): bump vue from 3.4.18 to 3.4.27 [[GH-60](https://github.com/danroux/sk8l-ui/issues/60)]
* ci/dependabot: npm:(deps): bump vue-router from 4.3.1 to 4.3.2 [[GH-70](https://github.com/danroux/sk8l-ui/issues/70)]
* ci/dependabot: npm:(deps-dev): bump @bufbuild/protobuf from 1.7.2 to 1.9.0 [[GH-64](https://github.com/danroux/sk8l-ui/issues/64)]
* ci/dependabot: npm:(deps-dev): bump @connectrpc/connect-web from 1.3.0 to 1.4.0 [[GH-69](https://github.com/danroux/sk8l-ui/issues/69)]
* ci/dependabot: npm:(deps-dev): bump @vue/test-utils from 2.4.4 to 2.4.6 [[GH-55](https://github.com/danroux/sk8l-ui/issues/55)]
* ci/dependabot: npm:(deps-dev): bump eslint from 8.56.0 to 9.2.0 [[GH-63](https://github.com/danroux/sk8l-ui/issues/63)]
* ci/dependabot: npm:(deps-dev): bump eslint-plugin-vue from 8.7.1 to 9.26.0 [[GH-65](https://github.com/danroux/sk8l-ui/issues/65)]
* ci/dependabot: npm:(deps-dev): bump jest from 27.5.1 to 29.7.0 [[GH-62](https://github.com/danroux/sk8l-ui/issues/62)]
* ci/dependabot: npm:(deps-dev): bump vite from 5.2.9 to 5.2.11 [[GH-61](https://github.com/danroux/sk8l-ui/issues/61)]

## v0.12.0 (May 07, 2024)

ENHANCEMENTS:

* Add logo, fix jobRow.finishedAt and test CronJobRow/JobRow elements [[GH-54](https://github.com/danroux/sk8l-ui/issues/54)]
* ci/dependabot: docker:(deps): bump node from 22.0.0-bookworm-slim to 22.1.0-bookworm-slim

docker:(deps): bump node

Bumps node from 22.0.0-bookworm-slim to 22.1.0-bookworm-slim.

---
updated-dependencies:
- dependency-name: node
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-53](https://github.com/danroux/sk8l-ui/issues/53)]
* ci/dependabot: gha:(deps): bump actions/checkout from 4.1.2 to 4.1.4

gha:(deps): bump actions/checkout from 4.1.2 to 4.1.4

Bumps [actions/checkout](https://github.com/actions/checkout) from 4.1.2 to 4.1.4.
- [Release notes](https://github.com/actions/checkout/releases)
- [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
- [Commits](https://github.com/actions/checkout/compare/v4.1.2...0ad4b8fadaa221de15dcec353f45205ec38ea70b)

---
updated-dependencies:
- dependency-name: actions/checkout
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-52](https://github.com/danroux/sk8l-ui/issues/52)]
* ci/dependabot: npm:(deps): bump cronstrue from 2.48.0 to 2.49.0

npm:(deps): bump cronstrue from 2.48.0 to 2.49.0

Bumps [cronstrue](https://github.com/bradymholt/cronstrue) from 2.48.0 to 2.49.0.
- [Release notes](https://github.com/bradymholt/cronstrue/releases)
- [Changelog](https://github.com/bradymholt/cRonstrue/blob/main/CHANGELOG.md)
- [Commits](https://github.com/bradymholt/cronstrue/compare/v2.48.0...v2.49.0)

---
updated-dependencies:
- dependency-name: cronstrue
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-34](https://github.com/danroux/sk8l-ui/issues/34)]
* ci/dependabot: npm:(deps-dev): bump @connectrpc/connect from 1.3.0 to 1.4.0

npm:(deps-dev): bump @connectrpc/connect from 1.3.0 to 1.4.0

Dependabot couldn't find the original pull request head commit, ecdbd1ba458ef99aca6175c00e1d697b9951ee71. [[GH-41](https://github.com/danroux/sk8l-ui/issues/41)]

## v0.11.0 (May 02, 2024)

ENHANCEMENTS:

* Add /jobs/:namespace to list jobs in the namespace [[GH-47](https://github.com/danroux/sk8l-ui/issues/47)]
* ci/dependabot: docker deps:(deps): bump cypress/included from 13.7.3 to 13.8.1

docker deps:(deps): bump cypress/included from 13.7.3 to 13.8.1

Bumps cypress/included from 13.7.3 to 13.8.1.

---
updated-dependencies:
- dependency-name: cypress/included
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-46](https://github.com/danroux/sk8l-ui/issues/46)]
* ci/dependabot: docker deps:(deps): bump node from 21.7.3-bookworm-slim to 22.0.0-bookworm-slim

docker deps:(deps): bump node

Bumps node from 21.7.3-bookworm-slim to 22.0.0-bookworm-slim.

---
updated-dependencies:
- dependency-name: node
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-49](https://github.com/danroux/sk8l-ui/issues/49)]
* ci/dependabot: gha deps:(deps): bump actions/checkout from 4.1.2 to 4.1.4

gha deps:(deps): bump actions/checkout from 4.1.2 to 4.1.4

Bumps [actions/checkout](https://github.com/actions/checkout) from 4.1.2 to 4.1.4.
- [Release notes](https://github.com/actions/checkout/releases)
- [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
- [Commits](https://github.com/actions/checkout/compare/9bb56186c3b09b4f86b1c65136769dd318469633...0ad4b8fadaa221de15dcec353f45205ec38ea70b)

---
updated-dependencies:
- dependency-name: actions/checkout
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-45](https://github.com/danroux/sk8l-ui/issues/45)]

## v0.10.0 (April 24, 2024)

ENHANCEMENTS:

* ci/dependabot: Configure dependabot version updates [[GH-15](https://github.com/danroux/sk8l-ui/issues/15)]
* ci/dependabot: docker deps:(deps): bump nginx from 1.25.3-alpine3.18-slim to 1.25.4-alpine3.18-slim

docker deps:(deps): bump nginx

Bumps nginx from 1.25.3-alpine3.18-slim to 1.25.4-alpine3.18-slim.

---
updated-dependencies:
- dependency-name: nginx
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-16](https://github.com/danroux/sk8l-ui/issues/16)]
* ci/dependabot: docker deps:(deps): bump node from 20.5.1-bookworm-slim to 21.7.3-bookworm-slim

docker deps:(deps): bump node

Bumps node from 20.5.1-bookworm-slim to 21.7.3-bookworm-slim.

---
updated-dependencies:
- dependency-name: node
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-18](https://github.com/danroux/sk8l-ui/issues/18)]
* ci/dependabot: gha deps:(deps): bump actions/checkout from 4.1.1 to 4.1.2

gha deps:(deps): bump actions/checkout from 4.1.1 to 4.1.2

Bumps [actions/checkout](https://github.com/actions/checkout) from 4.1.1 to 4.1.2.
- [Release notes](https://github.com/actions/checkout/releases)
- [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
- [Commits](https://github.com/actions/checkout/compare/v4.1.1...9bb56186c3b09b4f86b1c65136769dd318469633)

---
updated-dependencies:
- dependency-name: actions/checkout
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-32](https://github.com/danroux/sk8l-ui/issues/32)]
* ci/dependabot: gha deps:(deps): bump azure/setup-helm from 4.1.0 to 4.2.0

gha deps:(deps): bump azure/setup-helm from 4.1.0 to 4.2.0

Bumps [azure/setup-helm](https://github.com/azure/setup-helm) from 4.1.0 to 4.2.0.
- [Release notes](https://github.com/azure/setup-helm/releases)
- [Changelog](https://github.com/Azure/setup-helm/blob/main/CHANGELOG.md)
- [Commits](https://github.com/azure/setup-helm/compare/v4.1.0...v4.2.0)

---
updated-dependencies:
- dependency-name: azure/setup-helm
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-31](https://github.com/danroux/sk8l-ui/issues/31)]
* ci/dependabot: npm deps:(deps): bump @grpc/grpc-js from 1.10.0 to 1.10.6

npm deps:(deps): bump @grpc/grpc-js from 1.10.0 to 1.10.6

Bumps [@grpc/grpc-js](https://github.com/grpc/grpc-node) from 1.10.0 to 1.10.6.
- [Release notes](https://github.com/grpc/grpc-node/releases)
- [Commits](https://github.com/grpc/grpc-node/compare/@grpc/grpc-js@1.10.0...@grpc/grpc-js@1.10.6)

---
updated-dependencies:
- dependency-name: "@grpc/grpc-js"
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-19](https://github.com/danroux/sk8l-ui/issues/19)]
* ci/dependabot: npm deps:(deps): bump ip from 2.0.0 to 2.0.1

npm deps:(deps): bump ip from 2.0.0 to 2.0.1

Bumps [ip](https://github.com/indutny/node-ip) from 2.0.0 to 2.0.1.
- [Commits](https://github.com/indutny/node-ip/compare/v2.0.0...v2.0.1)

---
updated-dependencies:
- dependency-name: ip
  dependency-type: indirect
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-37](https://github.com/danroux/sk8l-ui/issues/37)]
* ci/dependabot: npm deps:(deps): bump vue-router from 4.2.5 to 4.3.0

npm deps:(deps): bump vue-router from 4.2.5 to 4.3.0

Bumps [vue-router](https://github.com/vuejs/router) from 4.2.5 to 4.3.0.
- [Release notes](https://github.com/vuejs/router/releases)
- [Commits](https://github.com/vuejs/router/compare/v4.2.5...v4.3.0)

---
updated-dependencies:
- dependency-name: vue-router
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-26](https://github.com/danroux/sk8l-ui/issues/26)]
* ci/dependabot: npm deps:(deps): bump vue-router from 4.3.0 to 4.3.1

npm deps:(deps): bump vue-router from 4.3.0 to 4.3.1

Bumps [vue-router](https://github.com/vuejs/router) from 4.3.0 to 4.3.1.
- [Release notes](https://github.com/vuejs/router/releases)
- [Commits](https://github.com/vuejs/router/compare/v4.3.0...v4.3.1)

---
updated-dependencies:
- dependency-name: vue-router
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-33](https://github.com/danroux/sk8l-ui/issues/33)]
* ci/dependabot: npm deps:(deps-dev): bump vite from 5.1.1 to 5.2.9

npm deps:(deps-dev): bump vite from 5.1.1 to 5.2.9

Bumps [vite](https://github.com/vitejs/vite/tree/HEAD/packages/vite) from 5.1.1 to 5.2.9.
- [Release notes](https://github.com/vitejs/vite/releases)
- [Changelog](https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md)
- [Commits](https://github.com/vitejs/vite/commits/v5.2.9/packages/vite)

---
updated-dependencies:
- dependency-name: vite
  dependency-type: direct:development
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> [[GH-29](https://github.com/danroux/sk8l-ui/issues/29)]
* gha/ci: Execute smoke tests on GHA/CI [[GH-28](https://github.com/danroux/sk8l-ui/issues/28)]
* tests: Smoke tests: Test cronjob and pods pages [[GH-38](https://github.com/danroux/sk8l-ui/issues/38)]

IMPROVEMENTS:

* k8s: Update protobuf files for k8s v1.29.2 [[GH-36](https://github.com/danroux/sk8l-ui/issues/36)]

BUG FIXES:

* gha/docker: Remove branch name from .docker workflow for now [[GH-30](https://github.com/danroux/sk8l-ui/issues/30)]

## v0.9.0 (March 19, 2024)

BUG FIXES:

* Fix CronjobRow component that broke when `terminationDetails` needed to be displayed but it wasn't cast to Number. [[GH-13](https://github.com/danroux/sk8l-ui/issues/13)]
* Fix PolyLine component that broke because `#totals()` collected fields with outdated names. [[GH-13](https://github.com/danroux/sk8l-ui/issues/13)]
* Fix diverse capitalization issues in CronJob component [[GH-13](https://github.com/danroux/sk8l-ui/issues/13)]

DEPENDENCIES:

* Remove `axios` [[GH-13](https://github.com/danroux/sk8l-ui/issues/13)]

## v0.8.0 (February 29, 2024)

ENHANCEMENTS:

* grafana: Display json file that can be imported into Grafana to create a base Dashboard. [[GH-11](https://github.com/danroux/sk8l-ui/issues/11)]

## v0.7.0 (February 17, 2024)

NOTES:

* dependencies: Remove vue/cli related dependencies && use different octicons [[GH-9](https://github.com/danroux/sk8l-ui/issues/9)]

## v0.6.0 (February 16, 2024)

IMPROVEMENTS:

* Display pods with containers waiting when errored. Use cronjob/job.failed && update labels, counters, status components [[GH-6](https://github.com/danroux/sk8l-ui/issues/6)]
* security: Upgrade vulnerable dependencies, migrate to vite, connectrpc [[GH-7](https://github.com/danroux/sk8l-ui/issues/7)]

## v0.5.0 (February 01, 2024)

IMPROVEMENTS:

* Set USER on Dockerfiles to make it possible to run the container as non root(securityContext). [[GH-4](https://github.com/danroux/sk8l-ui/issues/4)]
* Split the process of replacing env vars to another step: Take it out of 'run_app.sh' and move it to '
replace-env-vars.sh'. [[GH-4](https://github.com/danroux/sk8l-ui/issues/4)]
* Update Docker base image. [[GH-4](https://github.com/danroux/sk8l-ui/issues/4)]

## 0.4.0 (Dec 6, 2023)

ENHANCEMENT:

* Add Makefile [[GH-2](https://github.com/danroux/sk8l-ui/issues/2)]
* Set up CHANGELOG && .changelog [[GH-2](https://github.com/danroux/sk8l-ui/issues/2)]
* Set up release-notes generation on CI [[GH-2](https://github.com/danroux/sk8l-ui/issues/2)]
* Tag docker image on docker GHA [[GH-2](https://github.com/danroux/sk8l-ui/issues/2)]