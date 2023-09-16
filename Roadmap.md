## Docker host

Initially, we do not expect the usual high amount of data for a SIEM stack. The simplest and safest route is to install Docker and Compose on our production host, then connect to it over SSH.

* [Choose host (OS)](https://github.com/tymyrddin/ipa-siem-stack/issues/1)
* [Setting up and hardening Docker host](https://github.com/tymyrddin/ipa-siem-stack/issues/2)
* [Installing Docker and Docker Compose](https://github.com/tymyrddin/ipa-siem-stack/issues/3)
* [Set up certificates](https://github.com/tymyrddin/ipa-siem-stack/issues/4)

## Dockers

We can beg, borrow, and steal, and fork existing Dockers to make changes and build our own stack for IPA project purposes. IOW, we use [Wazuh-docker](https://github.com/wazuh/wazuh-docker), make some necessary changes, and put a Graylog docker in between the Backend Storage and the Dashboard.

* [Wazuh Indexer (SIEM Backend storage)](https://github.com/tymyrddin/ipa-siem-stack/issues/5)
* [Wazuh Dashboard (Kibana)](https://github.com/tymyrddin/ipa-siem-stack/issues/6)
* [Graylog](https://github.com/tymyrddin/ipa-siem-stack/issues/7)
* [Wazuh Manager/Agents (Wazuh server)](https://github.com/tymyrddin/ipa-siem-stack/issues/8)
* Grafana
* MISP
* OpenCTI
* TheHIVE/Cortex
* Velociraptor/Agents
* Shuffle
* InfluxDB/Telegraf