<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Changedetection.io

This is an [Ansible](https://www.ansible.com/) role which installs [Changedetection.io](https://github.com/dgtlmoon/changedetection.io) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Changedetection.io is a simple website change detection and restock monitoring solution.

See the project's [documentation](https://github.com/dgtlmoon/changedetection.io/blob/master/README.md) to learn what Changedetection.io does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Changedetection.io with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# changedetection                                                      #
#                                                                      #
########################################################################

changedetection_enabled: true

########################################################################
#                                                                      #
# /changedetection                                                     #
#                                                                      #
########################################################################
```

### Set the hostname

To enable Changedetection.io you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
changedetection_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

### Enable Playwright webdriver for advanced options (optional)

You can optionally have the instance connect to [Browserless](https://github.com/browserless/browserless) for advanced options like using Javascript or the Visual Selector tool.

To enable the integration, add the following configuration to your `vars.yml` file:

```yaml
changedetection_changedetection_environment_variables_playwright_driver_url: YOUR_BROWSERLESS_INSTANCE_ENDPOINT_HERE
```

Make sure to replace `YOUR_BROWSERLESS_INSTANCE_ENDPOINT_HERE` with your own value.

If you are looking for an Ansible role for Browserless, you can check out [ansible-role-browserless](https://github.com/mother-of-all-self-hosting/ansible-role-browserless) maintained by the [Mother-of-All-Self-Hosting (MASH)](https://github.com/mother-of-all-self-hosting) team.

>[!NOTE]
> The bundled Browserless installation that this role used to provide has been removed.

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `changedetection_environment_variables_additional_variables` variable

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, the Changedetection.io instance becomes available at the URL specified with `changedetection_hostname` and `changedetection_path_prefix`. With the configuration above, the service is hosted at `https://example.com`.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu changedetection` (or how you/your playbook named the service, e.g. `mash-changedetection`).

#### Increase logging verbosity

If you want to increase the verbosity, add the following configuration to your `vars.yml` file:

```yaml
changedetection_environment_variables_logger_level: DEBUG
```
