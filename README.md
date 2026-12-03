# Ajustes no README do petlink-backend

O README atual já é bom: tabela de tecnologias, instalação, credenciais de teste, estrutura e rotas completas. Aplicar só os ajustes abaixo.

## 1. Adicionar seção de configuração (.env)

Inserir logo após a seção "Instalação e Execução":

```markdown
## Configuração

Copie `.env.example` para `.env` e preencha:

```bash
cp .env.example .env
```

| Variável     | Obrigatória | Descrição                                          |
|--------------|-------------|----------------------------------------------------|
| `JWT_SECRET` | Sim         | Chave usada para assinar os tokens JWT. O servidor não inicia sem ela. |
| `PORT`       | Não         | Porta do servidor (padrão: 3001).                 |
```

Motivo: a chave JWT passou a ser lida só da variável de ambiente (antes estava escrita no código). Sem essa seção, quem clonar o repo não sabe por que o servidor não sobe.

## 2. Adicionar repositórios relacionados

Adicionar no fim do arquivo:

```markdown
## Repositórios relacionados

- **Frontend:** https://github.com/Nin40301/petlink-frontend
```

## 3. Remover a seção "Branch de Entrega"

Apagar o bloco:

```bash
git checkout entrega-backend-n2
```

Motivo: é resíduo da entrega da disciplina, não faz sentido num README público.

## 4. Manter como está

- Tabela de tecnologias, credenciais de teste, estrutura do projeto e tabelas de rotas: não mexer, estão corretas e conferem com o código.
