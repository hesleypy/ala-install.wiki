# Infraestrutura

## Ambiente de homologação

### Host para instalação

Também chamado de *Ansible Management*, é a máquina responsável pelo controle dos hosts utilizados pelo portal. Seu acesso deve ser realizado via `ssh`.

Hostname | Distribuição
:-- | :--
SIBBR-SSH | [Ubuntu](https://www.ubuntu.com/) 16.04 LTS

**1.** Atualizar *[Ubuntu](https://www.ubuntu.com/) 16.04 LTS*

```shell
sudo apt-get update
sudo apt-get upgrade
```

**2.** Instalar *[Ansible](https://www.ansible.com/) 2.5.4*

```shell
sudo apt-get install software-properties-common python-dev git python-pip
sudo pip install setuptools
sudo pip install -I ansible==2.5.4
```

### Hosts para homologação

São as máquinas utilizadas para as validações de funcionalidades candidatas a promoção em produção. Já foram criadas conforme tabela abaixo e configuradas de acordo com os passos subsequentes.

Hostname | Descrição
:-- | :--
SIBBR-PORTAL | Portal ALA
SIBBR-POSTGRESQL | Repositório de dados
SIBBR-MYSQL | Repositório de dados
SIBBR-CASSANDRA | Repositório de dados
SIBBR-PORTAL-ESPACIAL | Portal Espacial ALA
SIBBR-NFS | Repositório de arquivos

**1.** Baixar *[sibbr/ala-install](https://github.com/hesleypy/ala-install)*

```shell
mkdir ~/Documents && mkdir ~/Documents/github && cd ~/Documents/github && git clone git@github.com:hesleypy/ala-install.git
```

### Portal ALA

**1.** Configurar *IP*

Será necessário ter configurado no arquivo `/etc/hosts`, qual **IP** esta relacionado aos **hostnames**, para que o `ansible` faça o `ssh` corretamente. Por exemplo:

```
11.11.11.11	sibbr-cassandra
12.12.12.12	sibbr-portal	ala.sibbr.rnp.br
```

**2.** Configurar *Hosts* (**sibbr-cassandra** + **sibbr-portal**)

```bash
cd ala-install/ansible && ansible-playbook ala-portal-hmg-br.yml -i inventories/sibbr-portal -u <USERNAME_HERE> -k -K -b
```
> **Nota:**
> - Substituir **<USERNAME_HERE>** pelo usuário com acesso administrativo.
> - Serão solicitados **2 senhas de acesso**: Uma senha para o `ssh`, e outra senha para executar as configurações com o `sudo` habilitado.

**3.** Acessar *Portal*

> :rocket: <http://ala.sibbr.rnp.br>

### Portal Espacial ALA

**1.** Configurar *IP*

Será necessário ter configurado no arquivo `/etc/hosts`, qual **IP** esta relacionado aos **hostnames**, para que o `ansible` faça o `ssh` corretamente. Por exemplo:

```
11.11.11.11	sibbr-postgresql
12.12.12.12	sibbr-portal-espacial	sibbr-portal-espacial.rnp.br
```

**2.** Configurar *Hosts* (**sibbr-postgresql** + **sibbr-portal-espacial**)

```bash
cd ala-install/ansible && ansible-playbook ala-portal-espacial-hmg-br.yml -i inventories/sibbr-portal-espacial -u <USERNAME_HERE> -k -K -b
```
> **Nota:**
> - Substituir **<USERNAME_HERE>** pelo usuário com acesso administrativo.
> - Serão solicitados **2 senhas de acesso**: Uma senha para o `ssh`, e outra senha para executar as configurações com o `sudo` habilitado.

**3.** Acessar *Portal Espacial*

> :rocket: <http://sibbr-portal-espacial.rnp.br>
