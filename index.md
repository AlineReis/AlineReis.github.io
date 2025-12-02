# RESUMO DE CONTEÚDO DAS HARD SKILLS - MÓDULO I

---

## Redes e Internet – Professor Kenji

### Resumo dos Conceitos (em tópicos, claros e didáticos)

---

### Conceito de Rede de Computadores

* Conjunto de dispositivos que trocam informações e compartilham recursos.
* Baseado em protocolos e padrões que garantem comunicação entre tecnologias diferentes.
* Permite colaboração, automação, acesso remoto e funcionamento da Internet.

---

### Benefícios das Redes

* Compartilhamento de arquivos e impressoras
* Acesso remoto a sistemas
* Colaboração entre equipes
* Escalabilidade e organização da infraestrutura
* Redução de custos operacionais
* Monitoramento centralizado e administração facilitada

---

### Tipos de Redes

#### LAN – Local Area Network

* Rede local, pequena, privada e de alta velocidade
* Usada em casas, empresas e escritórios

#### MAN – Metropolitan Area Network

* Abrange áreas urbanas inteiras
* Utilizada por provedores e instituições de grande porte

#### WAN – Wide Area Network

* Conecta cidades, países e continentes
* A maior WAN é a própria Internet

---

### Topologias de Rede

* **Barramento (Bus)**: simples, todos no mesmo cabo; pouca tolerância a falhas
* **Estrela (Star)**: dispositivos ligados a um ponto central; mais usada
* **Malha (Mesh)**: alta redundância e tolerância a falhas
* **Anel (Ring)**: comunicação em círculo; pouco usada atualmente

---

### Modelo OSI – 7 Camadas

1. **Física** – cabos, sinais e conectores
2. **Enlace** – MAC address, detecção de erros
3. **Rede** – IP e roteamento
4. **Transporte** – segmentação, controle de fluxo
5. **Sessão** – controle das conexões
6. **Apresentação** – criptografia e formatação
7. **Aplicação** – HTTP, DNS, FTP, SMTP

---

### Modelo TCP/IP – 4 Camadas

* **Acesso à Rede** – Ethernet, Wi-Fi
* **Internet** – IP, roteamento
* **Transporte** – TCP, UDP
* **Aplicação** – HTTP, SMTP, DNS

---

### Endereçamento IP

#### IPv4

* 32 bits
* Limitação de endereços
* Uso intensivo de NAT

#### IPv6

* 128 bits
* Praticamente ilimitado
* Roteamento mais eficiente e suporte nativo à segurança

---

### Máscara de Rede e Subnetting

* Divide redes grandes em partes menores
* Melhora organização, desempenho e segurança
* Envolve cálculos de hosts, broadcast, intervalos e CIDR

---

### NAT – Network Address Translation

* Permite que vários dispositivos usem um único IP público
* Essencial no funcionamento do IPv4
* Melhora segurança e reduz consumo de endereços públicos

---

### TCP x UDP

#### TCP

* Confiável, orientado à conexão
* Reenvio de pacotes perdidos
* Garantia de ordem
* Ideal para web, APIs, sistemas bancários, downloads

#### UDP

* Sem verificação de entrega
* Baixa latência
* Ideal para jogos, streaming e chamadas de voz

---

### DNS – Sistema de Nomes de Domínio

* Converte nomes como *youtube.com* para endereços IP
* Envolve servidores raiz, TLD (.com, .br) e autoritativos

---

### DHCP – Protocolo de Configuração Dinâmica

* Atribui IP, máscara, gateway e DNS automaticamente
* Evita erros humanos
* Muito usado em redes domésticas e empresariais

---

### Dispositivos de Rede

* **Hub** – envia tudo para todos
* **Switch** – envia somente para o destinatário (MAC)
* **Roteador** – conecta redes diferentes
* **Modem** – converte sinais do provedor
* **Access Point** – amplia o Wi-Fi

---

### HTTP e HTTPS

* **HTTP** – comunicação sem criptografia
* **HTTPS** – usa SSL/TLS para proteger dados
* Essencial para sites modernos

---


---

# Git e GitHub – Prof. Marcotti e Mentor Leonardo Mori

### Resumo didático + comandos essenciais usados em projetos reais

---

## O que é Git?

* Sistema de controle de versão distribuído
* Registra mudanças ao longo do tempo
* Facilita colaboração
* Funciona localmente e com serviços remotos (GitHub)

---

## Repositórios

### Repositório Local

Criar:

```
git init
```

### Repositório Remoto

Conectar:

```
git remote add origin URL
```

Ver remotos:

```
git remote -v
```

---

## Ciclo de Trabalho (add → commit → push)

Adicionar ao stage:

```
git add arquivo
git add .
```

Criar commit:

```
git commit -m "mensagem"
```

Enviar para o GitHub:

```
git push origin main
```

Trazer atualizações:

```
git pull
```

---

## Branches

Criar branch:

```
git branch nome
```

Trocar:

```
git checkout nome
```

Criar e trocar ao mesmo tempo:

```
git checkout -b nome
```

Ver branches:

```
git branch
```

Deletar branch local:

```
git branch -d nome
```

---

## Merge – Mesclando alterações

Mesclar branch na atual:

```
git merge nome-da-branch
```

Resolver conflitos:

1. Editar o arquivo marcado pelo Git
2. Remover as marcações de conflito
3. Finalizar com:

   ```
   git add .
   git commit
   ```

---

## Fetch x Pull

Baixar sem aplicar:

```
git fetch
```

Baixar e aplicar:

```
git pull origin main
```

---

## Clone – Copiar repositório remoto

```
git clone URL
```

---

## .gitignore

Arquivos que não devem ser rastreados (ex.: venv, .env):

```
venv/
.env
__pycache__/
```

---

## Comandos Adicionais Muito Usados

Ver status:

```
git status
```

Histórico:

```
git log --oneline
```

Criar stash:

```
git stash
```

Restaurar stash:

```
git stash pop
```

Remover arquivo do stage:

```
git reset arquivo
```

Reverter commit:

```
git revert HASH
```

Desfazer último commit (sem perder alterações):

```
git reset --soft HEAD~1
```

Forçar envio (cuidado):

```
git push -f
```

---

## GitHub e Colaboração

* **Pull Request (PR)** – solicitar merge para o repositório original
* **Code Review** – revisão de código entre colaboradores

---

