# Help Ub – Fintech Dashboard

Projeto desenvolvido para a disciplina de Desenvolvimento Web.

## Sobre o projeto

Tela de **Visão Geral da Conta** do sistema financeiro **Help Ub**.

### Tecnologias utilizadas
- HTML5
- CSS3 (arquivo separado `style.css`)
- Tailwind CSS (via CDN)
- Google Fonts – Inter

### Funcionalidades da tela
- Saldo disponível com ações rápidas (Transferir, Depositar, Pagar, Cartões)
- Painel de Investimentos com barras de distribuição
- Cards de resumo mensal (Entradas, Saídas, Reservado, Fatura)
- Lista de atividade recente
- Layout responsivo: sidebar no desktop, bottom nav no mobile

## Como abrir
1. Abra o arquivo `index.html` diretamente no navegador
2. Nenhuma instalação necessária – Tailwind é carregado via CDN

## Como subir no GitHub

```bash
# 1. Inicialize o repositório
git init

# 2. Adicione os arquivos
git add .

# 3. Faça o primeiro commit
git commit -m "feat: adiciona tela de dashboard do Help Ub"

# 4. Conecte ao repositório remoto (substitua pela sua URL)
git remote add origin https://github.com/SEU_USUARIO/helpub-fintech.git

# 5. Envie para o GitHub
git branch -M main
git push -u origin main
```

## Estrutura de arquivos
```
helpub/
├── index.html   ← tela principal
├── style.css    ← estilos customizados
└── README.md    ← este arquivo
```
