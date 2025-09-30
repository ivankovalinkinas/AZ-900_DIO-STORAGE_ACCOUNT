# 📘 Guia de Estudos AZ-900 - Storage Account

## 🚀 O que é uma Storage Account?

Uma **Storage Account** no Azure é como uma "caixa" na nuvem onde podemos guardar/armazenar diferentes tipos de dados.  
Ela é a **porta de entrada** para usar os serviços de armazenamento do Azure.  

Com ela você pode armazenar:
- Arquivos
- Imagens
- Vídeos
- Logs
- Discos Virtuais
- Dados de aplicações
- Mensagens de fila (para comunicação entre sistemas)
- Dados em tabelas (NoSQL)

Ou seja, é o **ponto principal** que organiza e dá acesso ao seu armazenamento na nuvem.

---

## 🔑 Características principais

- **Escalável**: cresce conforme a necessidade (quase ilimitado).
- **Seguro**: tem autenticação, criptografia e controle de acesso.
- **Alta disponibilidade**: dados podem ser replicados conforme a necessidade (ex.: em várias regiões).
- **Diversos tipos de dados**: cada necessidade tem um serviço mais apropriado, melhorando seu desempenho para os cenários específicos.
- **Acesso via Internet**: pode acessar por API, SDK, portal ou linha de comando.

---

## 📦 Tipos de Data Storage em uma Storage Account

Dentro de uma **Storage Account** você tem **quatro grandes serviços** de armazenamento, cada um deles com o seu uso apropriado:

---

### 1️⃣ Containers ( Blob Storage )

- Serve para guardar **arquivos não estruturados** como:
  - Imagens
  - PDFs
  - Vídeos
  - Backups

- **Container**: é como uma pasta onde os arquivos (chamados de **blobs**) ficam organizados.

- **Tipos de blobs**:
  - **Block Blob** → arquivos comuns (documentos, imagens, vídeos).
  - **Append Blob** → usados para logs.
  - **Page Blob** → usado para discos virtuais (ex.: VHDs de máquinas virtuais).

---

### 2️⃣ File Share (Azure Files)

- É como um **compartilhamento de rede** semelhante ao tradicional on-premises, no entando na nuvem da Azure.
- Permite que múltiplos Sistemas Operacionais (Windows, Linux ou macOS) acessem os arquivos ao mesmo tempo.
- Compatível com **protocolos SMB e NFS ** (os mesmos usados em servidores locais).
- Muito usado para **migração de arquivos locais** para a nuvem, clientes como AzCopy ou Storage Explorer podem auxiliar nesta tarefa.

---

### 3️⃣ Queue Storage

- Armazena **mensagens em fila**.
- Permite que aplicações **se comuniquem de forma assíncrona** (uma envia, outra processa depois).
- Cada mensagem pode ter até **64 KB**.
- Pode conter milhões de mensagens, até o limite da capacidade total de uma conta de armazenamento.

📌 Exemplo prático: <a href="https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/web-queue-worker" target="_blank">Web-Queue-Worker Architecture</a>

---

### 4️⃣ Table Storage

- Banco de dados não relacional **NoSQL**.
- Armazena informações em **entidades** (linhas) e **propriedades** (colunas).
- Muito rápido e barato para dados grandes e simples.

📌 Exemplo prático: Guardar dados de sensores IoT, como temperatura e umidade de uma sala de data center.

---

## 📊 Comparação rápida

| Serviço       | Melhor uso                         | Exemplo prático                |
|---------------|------------------------------------|--------------------------------|
| Blob Storage  | Arquivos não estruturados          | Fotos, vídeos, backups         |
| File Share    | Compartilhamento de arquivos       | Pastas acessíveis pela rede    |
| Queue Storage | Comunicação entre sistemas         | Fila de pedidos de e-commerce  |
| Table Storage | Dados NoSQL (chave-valor)          | Telemetria de sensores IoT     |

---

## 🌍 Redundância e Replicação

Quando você cria uma Storage Account, pode escolher **como os dados serão replicados**:

- **LRS (Locally Redundant Storage)** → 3 cópias na mesma região.
- **ZRS (Zone-Redundant Storage)** → cópias em zonas diferentes na mesma região.
- **GRS (Geo-Redundant Storage)** → cópias em outra região distante.
- **RA-GRS (Read-Access GRS)** → igual ao GRS, mas permite leitura da cópia secundária.

---

## 🔐 Segurança no Storage Account

- **Chaves de acesso**: cada conta tem 2 chaves principais.
- **SAS (Shared Access Signature)**: cria permissões temporárias para acesso.
- **Encriptação automática**: os dados são sempre criptografados em repouso.
- **Integração com Azure AD**: controle de acesso por identidade.
