
Análises e relatórios técnicos de segurança
# Hardening de PostgreSQL em Linux: desativando a escuta TCP desnecessária

Em um laboratório do TryHackMe, um inventário local com Nmap mostrou o PostgreSQL aceitando conexões TCP em `127.0.0.1:5432`. Como não identifiquei necessidade de conexão via TCP nesse ambiente, restringi o banco ao socket local para reduzir a superfície de ataque.

> **Escopo:** os testes foram feitos apenas a partir da própria máquina. Eles **não demonstram exposição do banco para a rede externa**.

## 1. Descoberta

```bash
nmap -sV 127.0.0.1
```
![Versão do Nmap e início da varredura](https://github.com/vini814/writeups/blob/main/figura%201%20inicio%20do%20invent%C3%A1rio%20%20nmap.png?raw=true) 

*Figura 1: início do inventário com Nmap 7.94SVN.*

A varredura encontrou sete portas TCP abertas no loopback:

| Porta | Serviço identificado |
|---|---|
| 22 | OpenSSH 9.6p1 |
| 53 | dnsmasq 2.91 |
| 111 | rpcbind |
| 5432 | PostgreSQL |
| 7777 | nginx 1.28.2 |
| 7778 | nginx 1.29.5 |
| 8443 | HTTPS alternativo |

 ![Resultado do inventário de portas](<figura 2 serviços identificados.png>)

*Figura 2: serviços identificados. O Nmap estimou o PostgreSQL como "9.6.0 or later"; o caminho de configuração indica a versão 16.*

## 2. Análise

A diretiva `#listen_addresses = 'localhost'` estava comentada. Nesse caso vale o padrão do PostgreSQL, que já é `localhost`, salvo se outro arquivo ou parâmetro o sobrescrever.

Portanto, o achado não é uma falha de exposição remota, e sim uma oportunidade de hardening: manter ativo somente o que o ambiente usa.
## 3. Causa-raiz

1. O PostgreSQL aceitava conexões TCP locais porque o padrão de `listen_addresses` é `localhost`.
2. A diretiva estava comentada, então o padrão não havia sido alterado, salvo sobrescrita em outro local.
3. Instalar um serviço não o ajusta ao uso de cada ambiente: isso depende de uma revisão de configuração.

**Prevenção:** após instalar um serviço, revisar em quais endereços e portas ele escuta (`ss -ltnp`) e desativar o que não for usado.

## 4. Risco

O risco é baixo. Alguém que já tivesse acesso à máquina poderia tentar se conectar ao banco via TCP local. A mudança fecha esse caminho, mas o socket local continua disponível e depende das regras de autenticação (`pg_hba.conf`) e de permissões.

## 5. Correção

Em `/etc/postgresql/16/main/postgresql.conf`, na seção `CONNECTIONS AND AUTHENTICATION`, troquei:

```conf
#listen_addresses = 'localhost'
```

por:

```conf
listen_addresses = ''
```

 ![Arquivo de configuração antes da alteração](<figura 3 arquivo antes da configuração.png>)

*Figura 3: arquivo de configuração antes da alteração.*

Depois, reiniciei o serviço:

```bash
systemctl restart postgresql
```

**Atenção:** essa opção desativa todo o acesso TCP, inclusive via `localhost`. Aplicações que dependem de TCP deixam de conectar.

## 6. Verificação

```bash
nmap -p 5432 127.0.0.1
```

Resultado: `5432/tcp closed postgresql`.

 ![Porta 5432 fechada após o reinício](<figura 4 porta fechada após o reinício.png>)

*Figura 4: porta fechada após o reinício. No print, o comando tem um erro de digitação (`- sV`), então a detecção de versão não foi aplicada, mas a porta 5432 foi verificada.*

## 7. Limitações e aprendizados

- As capturas vêm de sessões diferentes do laboratório (10/12/2026 e 16/12/2026), com IPs distintos.
- Não testei o acesso a partir de outra máquina, nem o acesso pelo socket local após a mudança.
- Uma porta aberta em `127.0.0.1` não significa que ela esteja exposta na rede. Para avaliar isso, é preciso conferir o endereço de escuta (`ss -ltnp`) e testar de fora.
