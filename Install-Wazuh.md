### Wazuh Node
* On the server you plan to install Wazuh on, run this:
  ```
  curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
  ```

### Wazuh Agents
* ***Make sure to change the WAZUH_AGENT_NAME field for each host you run these on***
* rpm
  * `sudo curl -o wazuh-agent-4.7.2-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.2-1.x86_64.rpm && sudo WAZUH_MANAGER='192.168.2.15' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='<agent-hostname>' rpm -ihv wazuh-agent-4.7.2-1.x86_64.rpm`
* deb
  * `sudo wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.2-1_amd64.deb && sudo WAZUH_MANAGER='184.171.152.54' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='<agent-hostname>' dpkg -i ./wazuh-agent_4.7.2-1_amd64.deb` 
