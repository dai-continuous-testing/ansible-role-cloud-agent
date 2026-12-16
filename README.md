Experitest - Cloud Agent ansible role
=========

This role will install \ uninstall cloud agent for mac os hosts

Requirements
------------

* [ansible-role-java](https://github.com/dai-continuous-testing/ansible-role-java) must be installed on all machines. <br>
* Supports mac os hosts only.

Role Variables
--------------

| Name | Description | Type | Default | Required |
|------|-------------|:----:|:-----:|:-----:|
| state | should the application be present or absent | present, absent | present | no |
| app_version | application version to install | string | 12.12.7794 | no |
| server_port | port number for the server | number | 8081 | no |
| extra_application_properties | additional props to be override in application.properties file | dict | {} | no |
| extra_xml_conf | extand xml configuration | dict | {} | no |
| extra_grid_logback_properties | additional props to be override in grid-logback.properties file | dict | {} | no |
| extra_logback_properties | additional props to be override in logback.properties file | dict | {} | no |
| extra_java_options | extand java options | array of strings | [] | no |
| installer_checksum | sha256 hash value to download and check the integrity of the installer file, to get hash value refer release notes | string |  | no |
| installation_root_folder | the root folder in which the application will be installed under cloud-agent-{version} folder | string | for mac: /Applications/Experitest <br> for windows: C:\\Experitest | no |
| java_version | java jre version to install | string | 8u292-b10 | no |
| custom_download_url | custom url to download the installation from (zip format) | string |  | no |
| custom_download_username | username to download from custom url on windows | string |  | no |
| custom_download_password | password to download from custom url on windows | string |  | no |
| start_after_install | should application start after installation is completed | boolean | True | no |
| clear_temp_folder | remove temp folder after installation | boolean | False | no |
| clear_before_install | removing old installation before installing new version | boolean | False | no |
| kill_notepad | kill notepad/notepadd++ apps on windows | boolean | False | no |
| maintain_supervision_files | maintain supervision files between installations | boolean | False | no |
| download | only download the release version | boolean | True | no || deploy | only deploy the release version | boolean | True | no |
| carplay_service_enabled | deploy the CarPlay XCUITest service (macOS only, opt-in). cloud.agent.useXCUITestForCarPlay=true should be added in cloudagent application.properties | boolean | False | no |
| carplay_version | CarPlay service version to install | string | tracks `app_version` | no |
| carplay_custom_download_url | url to download the CarPlay service zip; leave empty to use the S3/CDN default | string |  | no |
| carplay_service_port | port the CarPlay XCUITest service listens on | number | 9726 | no |
| carplay_java_bin | java binary used to run the CarPlay service | string | the agent's JRE (`java_bin`) | no |
| rosetta_x86_java_enabled | temporary workaround (macOS Apple Silicon only, opt-in per customer): launch the agent under Rosetta 2 (`arch -x86_64`) using an x86_64 JDK instead of the native arm64 JRE, to work around native libs (e.g. Xuggler) incompatible with arm64. Rosetta 2 and the x86_64 JDK at `rosetta_java_bin` must already be installed on the host - this role does not install them. Permanent fix tracked in SA-60348 | boolean | False | no |
| rosetta_java_bin | path to the x86_64 JDK used when `rosetta_x86_java_enabled` is true | string | `{{ installation_root_folder }}/jre/jdk-17.0.2.jdk/Contents/Home/bin/java` | no |

Example Playbook
----------------

#### [see working example](/example)
