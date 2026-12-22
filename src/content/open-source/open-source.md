# Open Source Contributions

## Contributions I've made to packages not owned or maintained by me
### I also have a bunch of first party open source packages! Check out my [projects page](/projects) for a list of those!
![a git visual](~content/open-source/git.png)

### [ashell (Linux status bar)](https://github.com/MalpenZibo/ashell) --- [fix(idle_inhibitor): recreate surface after layer surface close](https://github.com/MalpenZibo/ashell/commit/33a3d6f89203ac11851f75e59194fed11973d92e)
- Pull Request: https://github.com/MalpenZibo/ashell/pull/1204
- Fixes a bug where the idle inhibitor stopped working after a monitor disconnected (e.g., screen sleep).
  - Recreates the underlying Wayland layer surface if the compositor destroys it, instead of leaving the inhibitor attached to a dead surface.

### [Heimdall (self-hosted Dashboard)](https://github.com/linuxserver/Heimdall) --- [Add pinned & order to import/export](https://github.com/linuxserver/Heimdall/pull/1592)
- Pull Request: https://github.com/linuxserver/Heimdall/pull/1592
- Adds pinned status and display order to the import/export API, so backups fully preserve the home screen layout.

### [llama.cpp (LLM Inference tool)](https://github.com/ggml-org/llama.cpp) --- [metal: Implement ROLL op](https://github.com/ggml-org/llama.cpp/commit/ae2d34899e2a9a172c7f2090ed4dd366bbf25d0d)
- Pull Request: https://github.com/ggml-org/llama.cpp/pull/21946
- Enables full hardware acceleration for vision models (like Gemma-4) on Apple Silicon by implementing the ROLL operation for the Metal backend.
  - Instead of the Tensor roll (ROLL op) being simulated on the CPU, it will be done by Apple Silicon GPUs. This way the math can be done extremely fast in parallel instead of syncronously.
  - The ROLL op is used by vision transformer architectures to break images into multiple smaller images (windows) while shifting those windows over time; this ensures the model maintains relationships across the boundaries of each window.

### [llama.cpp (LLM Inference tool)](https://github.com/ggml-org/llama.cpp) --- [server: Introduce LLAMA_BUILD_WEBUI build flag to allow disabling the embedded web ui](https://github.com/ggml-org/llama.cpp/commit/ff934e29bc1d102bb77418f4c83a79d954220753)
- Pull Request: https://github.com/ggml-org/llama.cpp/pull/20158
- Allows users to build a lighter binary for those who don't need the web ui embedded but still want a llama-server
  - Added a CMAKE flag to disable building the embedded web ui
    - Usage: Add `-DLLAMA_BUILD_WEBUI=OFF` to the list of build flags or set `useWebUi = false;` in package override for nix. 

### [ashell (Linux status bar)](https://github.com/MalpenZibo/ashell) --- [Fix VPN list when there are too many VPNs](https://github.com/MalpenZibo/ashell/commit/a6b22824c4b3c1f94539115b63a1d8c55f8a6a23)
- Pull Request: https://github.com/MalpenZibo/ashell/pull/370
- Resolved a bug where the VPN chooser appeared blank when handling a large number of NetworkManager VPN profiles.
  - Improved the UX with alphabetical sorting, max-height limit, and padding so the scrollbar was not against the VPN toggle.

### [ente Authenticator (auth app)](https://github.com/ente-io/auth/) --- [Add Lastpass Authenticator import](https://github.com/ente-io/auth/commit/1f42338c2ac1010908bff97b457693ab9f1db501)
- Pull Request: https://github.com/ente-io/auth/pull/437
- This feature allows users to easily transfer their Time-Based One-Time Password (TOTP) 2-factor authentication codes from LastPass Authenticator to the ente Authenticator app.
  - To use this feature, use the "Transfer accounts" option within Lastpass Authenticator Settings and press "Export accounts to file". Then import the JSON downloaded in the ente Authenticator app.

### [Prerenderer](https://github.com/Tofandel/prerenderer/) --- [add warning if html-webpack-plugin is not found](https://github.com/Tofandel/prerenderer/commit/410ae86a6ffb1022a3706877dbf2408ba9f87a50)
- Pull Request: https://github.com/Tofandel/prerenderer/pull/75
- This change addresses three things for the prerenderer webpack plugin:
    - makes it ultra clear that HtmlWebpackPlugin is required and why
    - logging an error if during compilation if HtmlWebpackPlugin is not used -- if you don't use the HtmlWebpackPlugin, the afterEmit hook doesn't do anything and the plugin silently does nothing
    - logging an error if the entryPath is not found in the assets

### [VerneMQ Operator](https://github.com/vernemq/vmq-operator) --- [Update image location & change operator deployment apiVersion #22](https://github.com/vernemq/vmq-operator/commit/37f75f8fba0fee1435f5699c0accc39743065b14)
- Pull Request: https://github.com/vernemq/vmq-operator/pull/22
- This change was a result of my findings deploying the VMQ Operator to Kubernetes
    - Update base image to vernemq/vernemq
    - make operator deployment v1 instead of v1beta since in k8s 1.16 the apis have changed
    - all Deployments api/v1beta2 -> apps/v1
    - undo apiVersion change for node-exporter-daemonset 

### [hs100](https://github.com/jkbenaim/hs100) --- [Add build instructions for Ubuntu](https://github.com/jkbenaim/hs100/commit/ee2c7de86ba01b0ba27649265647a3f9f761c898) & [remove make from build instructions](https://github.com/jkbenaim/hs100/commit/75e80d3b6ea31e92aba00b2fa3bb3c53f9c870e7)
- Pull Request: https://github.com/jkbenaim/hs100/pull/5
- Just some documentation updates because I'm not a C developer in my day-to-day so it wasn't apparent to me how to build the binary. So I added some instructions to save the next person 5-15 minutes.

### [bumper](https://github.com/bmartin5692/bumper) --- [add LOG_TO_STDOUT env var](https://github.com/bmartin5692/bumper/commit/436830cdd6ac039e6053bb402fc23186246ebc59)
- Pull Request: https://github.com/bmartin5692/bumper/pull/104 
- This allows users to forgo logging to logs/ and write directly to stdout. Old containers were getting very huge in size due to logging.

### [docker-transmission-openvpn](https://github.com/haugene/docker-transmission-openvpn/) --- [Add LOG_TO_STDOUT environment variable + documentation](https://github.com/haugene/docker-transmission-openvpn/commit/e3d27e8172fb50e1532f01a24420a34899285ae7)
- Pull Request: https://github.com/haugene/docker-transmission-openvpn/pull/1379
- The environment variable DOCKER_LOG, when set to true already logged Transmission logs to stdout. In my opinion this was a poor name, so I added a new variable LOG_TO_STDOUT and added documentation for it.

### [docker-transmission-openvpn](https://github.com/haugene/docker-transmission-openvpn/) --- [Remove DOCKER_LOG in favor of LOG_TO_STDOUT](https://github.com/haugene/docker-transmission-openvpn/commit/e0eaa0e643041a6639c6779f311010e8d21bd56a)
- Pull Request: https://github.com/haugene/docker-transmission-openvpn/pull/1380
- Removes environment variable DOCKER_LOG since it was depreciated in above change.

### [odfe-monitor-cli](https://github.com/mihirsoni/odfe-monitor-cli) --- [Backup full destination info](https://github.com/mihirsoni/odfe-monitor-cli/commit/65993f1526a883dbc4b5c97e3a8ab1d6c875ab23)
- Pull Request: https://github.com/mihirsoni/odfe-monitor-cli/pull/12
- Added a feature to the OpenDistro for Elasticsearch (Kibana) CLI to backup full destination info for alerts/monitors

### [terraform-provider-datadog](https://github.com/DataDog/terraform-provider-datadog/) --- [Update documentation for synthetic retry syntax](https://github.com/DataDog/terraform-provider-datadog/commit/b8fcdbc870de0f277ecf2245b5d8867cd6507b98)
- Pull Request: https://github.com/DataDog/terraform-provider-datadog/pull/645
- Fixed a documentation error for the Datadog Terraform Provider that would cause errors in configuration

### [runelite](https://github.com/runelite/runelite/) --- [Wintertodt plugin: Round start notification](https://github.com/runelite/runelite/commit/80f0000f894e817ceb0cf2f7c427b75f75ccb6d8)
- Pull Request: https://github.com/runelite/runelite/pull/9201
- Added a round start notification for the minigame Wintertodt for a old school Runescape 3rd party client, Runelite