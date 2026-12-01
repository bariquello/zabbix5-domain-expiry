# Zabbix Domain Expiry Monitor (Zabbix 5.0)

Template e script para monitorar expiração de domínios `.br` e genéricos usando Zabbix 5.0.x.

O projeto utiliza um script externo (`check_domain.sh`) no servidor Zabbix para consultar RDAP/WHOIS e retorna o estado e os dias restantes até a expiração do domínio.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Importação em Massa no Windows](#importação-em-massa-no-windows)
- [Configurar Alertas](#configurar-alertas)
- [Solução de Problemas](#solução-de-problemas)
- [Estrutura de Arquivos](#estrutura-de-arquivos)

---

## Visão Geral

O monitoramento é realizado por meio de:

- Script externo `check_domain.sh`, executado pelo Zabbix Server
- Template Zabbix 5.0 com item do tipo *External check*
- Triggers para expiração, proximidade da expiração e falhas de consulta

### Estados monitorados

| Estado | Descrição | Severidade |
|---|---|---|
| `EXPIRED` | Domínio expirado | Disaster |
| `CRITICAL` | Expira em menos de 7 dias | High |
| `WARNING` | Expira em menos de 30 dias | Average |
| `ERROR` | Erro na consulta | Warning |

---

## Requisitos

- Zabbix Server 5.0.x
- Linux no servidor Zabbix
- Acesso root ou sudo no servidor Zabbix
- Pacotes: `whois`, `jq`, `curl` e `gawk`
- Python 3 no computador que executará a importação em massa
- Bibliotecas Python: `pyzabbix` e `requests`

---

## Instalação

### 1. Instalar dependências no servidor Zabbix

#### Debian/Ubuntu

```bash
sudo apt update
sudo apt install -y whois jq curl gawk
```

#### RHEL/CentOS/Rocky

```bash
sudo dnf install -y epel-release
sudo dnf install -y whois jq curl gawk
```

### 2. Instalar o script externo

```bash
git clone [https://github.com/bariquello/zabbix5-domain-expiry.git](https://github.com/bariquello/zabbix5-domain-expiry.git)
cd zabbix5-domain-expiry

sudo cp check_domain.sh /usr/lib/zabbix/externalscripts/
sudo chmod +x /usr/lib/zabbix/externalscripts/check_domain.sh
sudo chown zabbix:zabbix /usr/lib/zabbix/externalscripts/check_domain.sh
```

Verifique se o Zabbix está configurado para executar scripts externos:

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Confirme ou adicione:

```conf
ExternalScripts=/usr/lib/zabbix/externalscripts
```

Reinicie o serviço:

```bash
sudo systemctl restart zabbix-server
```

### 3. Testar manualmente

```bash
sudo -u zabbix /usr/lib/zabbix/externalscripts/check_domain.sh google.com.br
```

Saída esperada:

```json
{"state":"OK","days_left":272,"expire_date":"2027-05-18"}
```

### 4. Criar o template no Zabbix

1. Acesse **Configuration → Templates**
2. Clique em **Create template**
3. Preencha:

| Campo | Valor |
|---|---|
| Template name | `Domain Expiry` |
| Visible name | `Domain Expiry` |
| Groups | `Templates` |

4. Clique em **Save**

### 5. Criar o item

No template `Domain Expiry`, acesse **Items → Create item**:

| Campo | Valor |
|---|---|
| Name | `Domain Expiry Check` |
| Type | `External check` |
| Key | `check_domain.sh[{HOST.HOST}]` |
| Type of information | `Text` |
| Update interval | `1d` |
| History storage period | `7d` |

### 6. Criar as triggers

Crie as seguintes triggers no template:

#### Domínio expirado

| Campo | Valor |
|---|---|
| Name | `Domain {HOST.HOST} EXPIRED` |
| Severity | `Disaster` |
| Expression | `{Domain Expiry:check_domain.sh[{HOST.HOST}].str("EXPIRED")}=1` |

#### Expira em menos de 7 dias

| Campo | Valor |
|---|---|
| Name | `Domain {HOST.HOST} expiring in less than 7 days` |
| Severity | `High` |
| Expression | `{Domain Expiry:check_domain.sh[{HOST.HOST}].str("CRITICAL")}=1` |

#### Expira em menos de 30 dias

| Campo | Valor |
|---|---|
| Name | `Domain {HOST.HOST} expiring in less than 30 days` |
| Severity | `Average` |
| Expression | `{Domain Expiry:check_domain.sh[{HOST.HOST}].str("WARNING")}=1` |

#### Erro na consulta

| Campo | Valor |
|---|---|
| Name | `Domain {HOST.HOST} check ERROR` |
| Severity | `Warning` |
| Expression | `{Domain Expiry:check_domain.sh[{HOST.HOST}].str("ERROR")}=1` |

### 7. Criar hosts manualmente

Para cada domínio:

1. Acesse **Configuration → Hosts → Create host**
2. Preencha:

| Campo | Valor |
|---|---|
| Host name | `exemplo.com.br` |
| Visible name | `exemplo.com.br` |
| Groups | `Dominios` |
| Templates | `Domain Expiry` |

3. Clique em **Save**

> **Importante:** o nome do host deve ser exatamente o domínio, por exemplo `google.com.br`.

---

## Importação em Massa no Windows

O script `importar_dominios_zabbix_v5.py` lê um CSV exportado do Registro.br, cria os hosts no Zabbix, vincula o template `Domain Expiry` e os agrupa em `Dominios`.

### 1. Preparar o ambiente Windows

Abra o PowerShell na pasta do projeto:

```powershell
cd C:\Projetos\MonitoraDominiosZabbix5
```

Crie e ative um ambiente virtual Python:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instale as dependências:

```powershell
python -m pip install --upgrade pip
python -m pip install --no-cache-dir --retries 10 --timeout 120 pyzabbix requests
```

Confirme a instalação:

```powershell
python -m pip show pyzabbix requests
```

### 2. Preparar o CSV

1. Acesse o [Registro.br](https://registro.br)
2. Vá em **Meus Domínios**
3. Exporte o CSV
4. Salve o arquivo como:

```text
Dominios-Painel-Registrobr.csv
```

Coloque o arquivo na mesma pasta do script ou informe o caminho completo no parâmetro `--csv`.

### 3. Testar sem alterar o Zabbix

Antes de criar hosts, execute uma simulação:

```powershell
python .\importar_dominios_zabbix_v5.py --csv .\Dominios-Painel-Registrobr.csv --url "http://SEU-ZABBIX/zabbix" --usuario SEU_USUARIO --senha "SUA_SENHA" --template "Domain Expiry" --zabbix5 --dry-run
```

O parâmetro `--dry-run` valida o CSV e exibe o que seria criado, sem alterar o Zabbix.

### 4. Importar os domínios

Após validar o `--dry-run`, execute:

```powershell
python .\importar_dominios_zabbix_v5.py --csv .\Dominios-Painel-Registrobr.csv --url "http://SEU-ZABBIX/zabbix" --usuario SEU_USUARIO --senha "SUA_SENHA" --template "Domain Expiry" --zabbix5
```

Exemplo:

```powershell
python .\importar_dominios_zabbix_v5.py --csv .\Dominios-Painel-Registrobr.csv --url "http://192.168.254.40/zabbix" --usuario thiago.cavalcante --senha "SUA_SENHA" --template "Domain Expiry" --zabbix5
```

### 5. Quebrar o comando em várias linhas

No **PowerShell**, a continuação de linha é feita com crase `` ` ``, e não com `\`.

```powershell
python .\importar_dominios_zabbix_v5.py `
  --csv .\Dominios-Painel-Registrobr.csv `
  --url "http://SEU-ZABBIX/zabbix" `
  --usuario SEU_USUARIO `
  --senha "SUA_SENHA" `
  --template "Domain Expiry" `
  --zabbix5 `
  --dry-run
```

> A crase deve ser o último caractere de cada linha, sem espaço após ela.

### 6. Parâmetros disponíveis

| Parâmetro | Descrição |
|---|---|
| `--csv` | Caminho do CSV exportado do Registro.br |
| `--url` | URL base do Zabbix, por exemplo `http://192.168.254.40/zabbix` |
| `--usuario` | Usuário do Zabbix com permissão para criar hosts |
| `--senha` | Senha do usuário do Zabbix |
| `--grupo` | Grupo de hosts no Zabbix; padrão: `Dominios` |
| `--template` | Template a vincular aos hosts; padrão: `Domain Expiry` |
| `--zabbix5` | Habilita compatibilidade com Zabbix 5.0 |
| `--dry-run` | Executa simulação sem criar ou alterar hosts |

### 7. Segurança

Evite informar a senha diretamente na linha de comando quando possível, pois ela pode ficar registrada no histórico do PowerShell.

Alternativa mais segura: execute o script sem `--senha` e informe a senha quando solicitado, caso o script suporte entrada interativa.

Se a senha foi digitada em terminal, histórico, print ou mensagem compartilhada, altere-a no Zabbix.

---

## Configurar Alertas

### 1. Configurar e-mail

Acesse **Administration → General → Email** e configure o SMTP.

| Campo | Exemplo |
|---|---|
| SMTP server | `smtp.seudominio.com` |
| SMTP port | `587` |
| SMTP helo | `seudominio.com` |
| SMTP email | `zabbix@seudominio.com` |

### 2. Configurar mídia do usuário

Acesse **Administration → Users → [usuário] → Media → Add**:

| Campo | Valor |
|---|---|
| Type | `Email` |
| Send to | `seu-email@seudominio.com` |
| When active | `1-7,00:00-24:00` |
| Use if severity | `Warning`, `Average`, `High`, `Disaster` |

### 3. Criar action

Acesse **Configuration → Actions → Create action**:

| Campo | Valor |
|---|---|
| Name | `Domain Expiry Alerts` |
| Event source | `Triggers` |

Condição sugerida:

| Type | Operator | Value |
|---|---|---|
| Trigger name | `contains` | `Domain` |

Mensagem padrão sugerida:

```text
Subject: {TRIGGER.SEVERITY}: {TRIGGER.NAME}

Message:
Host: {HOST.NAME}
Domain: {HOST.HOST}
Status: {ITEM.LASTVALUE}
Severity: {TRIGGER.SEVERITY}
Date: {EVENT.DATE} {EVENT.TIME}
```

Em **Operations**, selecione o usuário ou grupo que receberá os alertas.

---

## Solução de Problemas

### O script não roda manualmente

Verifique permissões e execute como usuário `zabbix`:

```bash
ls -la /usr/lib/zabbix/externalscripts/check_domain.sh
sudo -u zabbix /usr/lib/zabbix/externalscripts/check_domain.sh google.com.br
```

### O item não coleta dados

1. Verifique o log do Zabbix:

```bash
sudo tail -f /var/log/zabbix/zabbix_server.log | grep -i "check_domain"
```

2. Force uma nova coleta em **Monitoring → Latest data**
3. Temporariamente, altere o intervalo do item de `1d` para `1m`
4. Após confirmar a coleta, retorne para `1d`

### Erro “No interfaces for host”

O Zabbix 5.0 exige pelo menos uma interface no host. O script de importação adiciona automaticamente uma interface dummy em `127.0.0.1:10050`.

### Erro de sintaxe no PowerShell

Não use `\` para quebrar linhas no PowerShell. Use crase `` ` `` ou execute o comando em uma única linha.

### Erro de rede ao instalar pacotes

Se o `pip` retornar `Connection broken` ou `IncompleteRead`, tente:

```powershell
python -m pip cache purge
python -m pip install --no-cache-dir --retries 10 --timeout 120 pyzabbix requests
```

Em redes corporativas, verifique proxy, firewall, VPN e inspeção SSL para os domínios `pypi.org` e `files.pythonhosted.org`.

---

## Estrutura de Arquivos

```text
zabbix-domain-expiry/
├── README.md
├── check_domain.sh
├── importar_dominios_zabbix_v5.py
└── Dominios-Painel-Registrobr.csv
```

---

## Notas

- Intervalo padrão de verificação: 1 dia
- Aviso de expiração: 30 dias antes
- Alerta crítico: 7 dias antes
- Compatível com domínios `.br` e a maioria dos TLDs genéricos

---

## Licença

MIT License

---

## Autor

Desenvolvido para monitoramento de domínios em ambiente de produção com Zabbix 5.0 LTS.
