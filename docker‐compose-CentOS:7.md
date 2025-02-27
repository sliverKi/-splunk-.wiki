## SH2 + IDX3 + HF1 + M1

```
networks:
  spnet:
    driver: bridge
    external: true
    ipam:
      config:
        - subnet: 1xx.1xx.A.0/24
          gateway: 1xx.1xx.A.1

services:
  sh1:
    env_file:
      - sp.env
    image: mycentos2:test
    command: sleep infinity
    container_name: sh1
    hostname: sh1
    environment:
      - SPLUNK_START_ARGS = --accept-license --answer-yes
      - SPLUNK_PASSWORD = ${SPLUNK_PASSWORD}
    ports:
      - 8000
      - 8089
    networks:
      spnet:
        ipv4_address: 1xx.1xx.A.xxx

  sh2:
    env_file:
      - sp.env
    image: mycentos2:test
    command: sleep infinity
    container_name: sh2
    hostname: sh2
    environment:
      - SPLUNK_START_ARGS = --accept-license --answer-yes
      - SPLUNK_PASSWORD = ${SPLUNK_PASSWORD}
    ports:
      - 8000
      - 8089
    networks:
      spnet:
        ipv4_address: 1xx.1xx.A.xxx

  idx1:
    env_file:
      - sp.env
    image: mycentos2:test
    command: sleep infinity
    container_name: idx1
    hostname: idx1
    environment:
      - SPLUNK_START_ARGS = --accept-license --answer-yes
      - SPLUNK_PASSWORD = ${SPLUNK_PASSWORD}
    ports:
      - 8000
      - 8089
    networks:
      spnet:
        ipv4_address: 1xx.1xx.A.xxx


  idx2:
    env_file:
      - sp.env
    image: mycentos2:test
    command: sleep infinity
    container_name: idx2
    hostname: idx2
    environment:
      - SPLUNK_START_ARGS = --accept-license --answer-yes
      - SPLUNK_PASSWORD = ${SPLUNK_PASSWORD}
    ports:
      - 8000
      - 8089
    networks:
      spnet:
        ipv4_address: 1xx.1xx.A.xxx


  idx3:
    env_file:
      - sp.env
    image: mycentos2:test
    command: sleep infinity
    container_name: idx3
    hostname: idx3
    environment:
      - SPLUNK_START_ARGS = --accept-license --answer-yes
      - SPLUNK_PASSWORD = ${SPLUNK_PASSWORD}
    ports:
      - 8000
      - 8089
    networks:
      spnet:
        ipv4_address: 1xx.1xx.A.xxx

  hf:
    env_file:
      - sp.env
    image: mycentos2:test
    command: sleep infinity
    container_name: hf
    hostname: hf
    environment:
      - SPLUNK_ADD = tcp 1514
      - SPLUNK_START_ARGS = --accept-license --answer-yes
      - SPLUNK_PASSWORD = ${SPLUNK_PASSWORD}
    ports:
      - 1514
      - 8000
      - 8089
    networks:
      spnet:
        ipv4_address: 1xx.1xx.A.xxx

  master:
    env_file:
      - sp.env
    image: mycentos2:test
    command: sleep infinity
    container_name: master
    hostname: master
    environment:
      - SPLUNK_START_ARGS = --accept-license --answer-yes
      - SPLUNK_PASSWORD = ${SPLUNK_PASSWORD}
    ports:
      - 8000
      - 8089
    networks:
      spnet:
        ipv4_address: 1xx.1xx.A.xxx
```

![Image](https://github.com/user-attachments/assets/59af84e7-25c1-44ab-91fc-836c9bb22c56)