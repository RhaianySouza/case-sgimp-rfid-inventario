# SGIMP – Sistema de Gestão Integrada de Materiais Perigosos
Plataforma web para rastreamento de materiais perigosos com RFID, inventário imutável, gestão de inspeções e suporte à conformidade ambiental em ambientes industriais e navais.

URL: 🔗 sgimp – [https://github.com/RhaianySouza](https://sgimp.com.br/)



## 📌 Status
🚧 Em desenvolvimento (MVP funcional)  
🔒 Código-fonte privado – documentação pública para avaliação técnica  



## 🎯 Objetivo
Garantir rastreabilidade completa de materiais perigosos ao longo do ciclo de vida, reduzindo falhas humanas por meio de leituras automatizadas via RFID e centralizando dados operacionais, históricos e gerenciais para auditoria, conformidade e governança.


## 🏗️ Arquitetura

RFID Reader → Frontend (React) → API REST (Node.js) → PostgreSQL

- Frontend: React, React Router, Context API, SASS
- Backend: Node.js, Express
- Banco de dados: PostgreSQL
- Autenticação: JWT
- Integração: leitura RFID em tempo real (via onda)
- Logs e auditoria: persistência controlada
- Tarefas automáticas: jobs agendados


## 🚀 Funcionalidades Principais

- Rastreamento de materiais por etiquetas RFID  
- Inventário imutável por unidade operacional  
- Estrutura hierárquica de localização (Área → Compartimento → Equipamento → Componente)  
- Cadastro e classificação de materiais (IHM / ONU)  
- Planejamento, execução e histórico de inspeções  
- Controle de movimentação (entrada, saída e pré-cadastro)  
- Logs de auditoria e notificações automáticas  
- Dashboard gerencial com indicadores operacionais  


## 🔄 Fluxo Principal

1. Geração de token de inspeção com validade configurável  
2. Leitura RFID em campo com registro automático de contexto  
3. Cadastro de etiquetas não reconhecidas  
4. Associação da etiqueta ao material e localização hierárquica  
5. Consolidação em inventário imutável  
6. Planejamento e execução de inspeções periódicas  
7. Emissão de relatórios e visualização em dashboard  

Fluxo detalhado disponível em `/docs`.



## 🧠 Modelo de Dados e Governança

- Inventários são **imutáveis** após geração  
- Histórico completo de leituras por etiqueta  
- Logs de todas as operações (retenção de 90 dias)  
- Suporte a auditoria e conformidade ambiental  
- Classificação de materiais conforme IHM e ONU  



## 🔐 Segurança

- Autenticação via JWT  
- Controle de acesso por usuário  
- Validação de dados no backend  
- Registro de logs de auditoria  
- Tokens temporários para inspeções em campo  



## 🛠️ Tecnologias Utilizadas

### Frontend
- React.js
- React Router
- Context API
- SASS
- FontAwesome

### Backend
- Node.js
- Express
- JWT

### Banco de Dados
- PostgreSQL

### Integrações
- Leitura RFID em tempo real
- Jobs agendados (verificação de prazos e notificações)



## 📂 Estrutura do Projeto

```
sgimp/
├── sgimp-frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   ├── hooks/
│   │   └── utils/
│
├── sgimp-backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── bots/        # tarefas automáticas
│   │   ├── uploads/
│   │   ├── seeds/
│   │   └── utils/
````

## ⚙️ Como Executar (ambiente local)

### Pré-requisitos
- Node.js
- PostgreSQL

### Backend
```bash
git clone https://github.com/RhaianySouza/SGIMP.git
cd sgimp/sgimp-backend
npm install
npm run dev
````

### Frontend
```bash
cd sgimp/sgimp-frontend
npm install
npm start
```

### Variáveis de ambiente
Backend `.env`:

```
DB_HOST=localhost
DB_PORT=5432
DB_USER=usuario
DB_PASS=senha
DB_NAME=sgimp
JWT_SECRET=chave_secreta
```

Frontend `.env`:

```
REACT_APP_BACKEND=http://localhost:3001
```

---
## 📊 Dashboard e Relatórios
* Quantidade de etiquetas por unidade operacional
* Top 10 materiais cadastrados
* Últimas leituras e status de movimentação
* Inspeções agendadas para os próximos 7 dias

## 🧪 Roadmap
* [x] Cadastro de materiais e etiquetas
* [x] Leitura RFID com contexto operacional
* [x] Inventário imutável
* [x] Módulo de inspeções
* [x] Dashboard gerencial
* [ ] Testes automatizados
* [ ] Containerização (Docker)
* [ ] API pública documentada (OpenAPI)
* [ ] Deploy em nuvem

## 🎯 Resultado
O SGIMP consolida inventário, inspeções e rastreabilidade em um fluxo único, aumentando a confiabilidade dos dados, reduzindo falhas operacionais e apoiando auditorias e conformidade ambiental em ambientes industriais e navais.


## 👩‍💻 Desenvolvimento
Projeto acadêmico e tecnológico focado em:

* Engenharia de software
* Rastreabilidade com RFID
* Governança de dados
* Sistemas industriais

Desenvolvido por:

🔗 Rhaiany Cezar de Souza – [https://github.com/RhaianySouza](https://github.com/RhaianySouza)

🔗 Henrique Franco – [https://github.com/henriqfranco](https://github.com/henriqfranco)

---
## 📄 Licença
Uso restrito. Código-fonte completo disponível mediante solicitação formal e autorização dos autores.
