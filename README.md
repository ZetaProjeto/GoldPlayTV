# GYMCORE 1.2 — protótipo de gestão de academias

## Teste com GitHub, Render e Neon
1. Crie um banco PostgreSQL separado no Neon. Copie a connection string com SSL (`sslmode=require`). Não publique a senha do banco.
2. Extraia o ZIP e envie o conteúdo da pasta gymcore (package.json na raiz) para um repositório privado no GitHub.
3. No Render crie um Web Service Node conectado ao repositório. Build: `npm install`. Start: `npm start`. Alternativamente use o render.yaml como Blueprint.
4. Em Environment configure DATABASE_URL (Neon), JWT_SECRET (segredo aleatório com pelo menos 32 caracteres), SUPERADMIN_EMAIL (seu e-mail), SUPERADMIN_PASSWORD (senha forte com pelo menos 12 caracteres) e TZ=America/Sao_Paulo.
5. Faça o deploy. O banco cria as tabelas automaticamente. Abra a URL do Render. Crie uma academia pela página pública. Para entrar como Superadmin use as credenciais de ambiente na mesma página de login. A role é verificada no servidor.

A senha do Superadmin é usada na criação inicial; mudar a variável após a criação não altera a senha já cadastrada. Nunca use credenciais reais em repositórios.

## Regras
Cada academia tem seus próprios alunos e lançamentos, filtrados pelo ID da conta autenticada no servidor. A renovação registra recebimento líquido, valor entregue e troco separadamente. A sugestão de vencimento é 30 dias após o maior entre a data atual e o vencimento anterior; o operador pode editar. Retiradas pessoais são separadas de custos. Avisos aparecem ao entrar quando houver vencimentos entre hoje e os próximos três dias. A tela de notificações também lista atrasados. O WhatsApp abre uma mensagem para envio manual.

## Limites desta versão
Protótipo para testes com dados fictícios. Não inclui cobrança online, planos comerciais/assinatura automática, foto de aluno, ficha de treino, controle de acesso físico, recuperação de senha, 2FA, equipe de funcionários ou integração automática de WhatsApp. Temas próprios (escuro, claro, azul, verde), não cópia exata do Agendê. Antes de produção: testar integração real PostgreSQL/Render, isolamento de contas, validações, políticas de privacidade e bases legais de tratamento, direitos de titulares, segurança de sessões, limites de tentativas, backups/restauração, auditoria e revisão LGPD. Não cadastrar dados reais de saúde durante os testes. Os dados não são apagados automaticamente.

## Atualização 1.1
- Backup do Neon e do ZIP anterior. Envie o conteúdo deste ZIP para a raiz do mesmo repositório, substituindo os arquivos correspondentes. Não altere DATABASE_URL, JWT_SECRET ou credenciais. O deploy cria as tabelas plans e billing_groups e a coluna students.group_id sem excluir dados existentes. Teste primeiro com uma base de teste.
- Menu lateral retrátil por mouse, botão para toque/teclado, 13 temas inspirados no catálogo administrativo do Agendê (paletas adaptadas, não CSS original). Saídas dentro de Financeiro.
- Planos: nome, valor integral, vigência em dias, edição e pausa. Cadastro e renovação oferecem seleção do plano; o servidor usa o preço cadastrado. O vencimento sugerido pode ser editado. Planos avulsos continuam disponíveis. Alterar o preço do catálogo não modifica automaticamente lançamentos anteriores.
- Grupos: crie primeiro os alunos e o plano de valor total, selecione pelo menos dois alunos ativos sem vínculo, responsável e vencimento. A criação não lança receita. Renovação em qualquer membro registra uma receita no responsável e atualiza os membros na mesma transação. Aviso de cobrança pelo responsável. Para alterar composição, desvincule e crie novamente; desvincular mantém vencimento, zera o valor individual e exige reconfiguração do plano individual. Histórico permanece no responsável. Não há cobrança bancária automática.
- Validação realizada: sintaxe JavaScript cliente e servidor. Não executado contra PostgreSQL real, Render ou navegador. Verifique cadastro, renovação individual, grupo, troco, alertas, isolamento de academias, mudança de temas e menu antes de usar dados reais.

## Atualização 1.2 — Premium Fitness
- Novo painel baseado na imagem aprovada: navegação com ícones, identificação da academia, barra superior, cartões de indicadores, banner fitness e gráfico de recebimentos dos últimos sete dias. A imagem de halteres é um recorte do modelo visual aprovado.
- Desktop: barra lateral compacta de 76px quando ociosa; expande ao passar o mouse ou acessar por teclado. No cabeçalho da barra expandida, o botão Fixar menu mantém o painel aberto; Recolher menu retorna ao modo automático. Em telas de toque, use o botão no cabeçalho. A preferência de fixação é local ao navegador.
- Indicadores e vencimentos usam os dados já existentes. Não foram adicionados menus fictícios de agenda, aulas ou treinos do mockup. Os 13 temas, planos, grupos e financeiro permanecem.
- O servidor e o esquema do banco são idênticos aos da versão 1.1. Não altere as variáveis de ambiente. Envie todos os arquivos, inclusive public/fitness-hero.jpg, ao mesmo repositório e faça o deploy. Faça backup antes de atualizar e pressione Ctrl+F5 após publicar.
- Validação: sintaxe JS cliente/servidor e navegação em Chromium desktop/celular com dados simulados. Não testado com PostgreSQL real nem publicado no Render. Confira todos os fluxos financeiros e temas no ambiente de teste.

## Versão 1.3.0 — Aviso de atualização

Preserva o layout e módulos da 1.2. O endpoint público `/api/version` fornece apenas versão e novidades de `release.json`, sem cache. O painel verifica após login, ao voltar à aba e a cada 60 segundos. Se houver um formulário aberto, o aviso espera seu fechamento. Ao clicar em OK, recarregar, grava o aceite por conta e versão no navegador e navega para uma URL com parâmetro de versão e de recarga. O aviso de mensalidades continua disponível e é mostrado no início após a recarga, se aplicável. A versão 1.2 já aberta não tem o verificador: precisa ser recarregada manualmente uma vez. Para futuras versões, atualize `release.json` e `package.json` e publique o código completo. Não há alteração nas tabelas ou variáveis de ambiente. Teste com dados fictícios antes de usar em produção.

## 1.4 — Gestão Premium
Atualize todos os arquivos, inclusive public/sounds. Preserve variáveis e faça backup do Neon. Sem novas tabelas. Dados da empresa, horários, som e foto são campos JSON existentes. O menu fica fixo no desktop e abre por botão no celular. Temas pelo atalho inferior. Vínculos em Alunos ou Planos; selecione os participantes e responsável. A renovação mantém a transação compartilhada da 1.3. A tela Próximos vencimentos agrupa cobranças por responsável. WhatsApp manual via wa.me. Sons MP3 copiados da versão Agendê 5.47.3 fornecida pelo usuário; confirme direitos de distribuição comercial. Som de vencimento uma vez por dia por sessão, sujeito a permissão do navegador. Os seis novos temas usam a mesma imagem fitness com paletas distintas. Foto HTTPS externa: use somente links autorizados, pois a hospedagem externa pode expor dados. Horários são informativos, não bloqueiam login. Financeiro com filtros e gráfico de sete dias independente do período. Não é integração bancária. Testar com dados fictícios antes de produção.

## 1.5 — Temas e vencimentos
- No cadastro, renovação e vínculo, selecione a data de início do plano e a duração cadastrada. O vencimento é sugerido em dias corridos (avulso: 30 dias), permanece editável e é recalculado quando a data inicial ou plano muda. A data de matrícula é independente. Ao abrir uma ficha existente, seu vencimento não é recalculado automaticamente. Na renovação antecipada, o início sugerido é o vencimento atual; em atraso, a data de hoje. O servidor mantém a regra de vencimento posterior e a transação de pagamento compartilhada. A data inicial é gravada no JSON dos alunos, sem novas tabelas.
- 19 IDs de temas preservados, com paletas revistas (incluindo seis claras). Black Iron, Red Strength, Pink Power e Electric Orange usam a imagem fitness já existente com sobreposição e desfoque no menu. Não são quatro fotografias diferentes.
- Atualize todos os arquivos no GitHub após backup do Neon. Preserve variáveis. O aviso de atualização continua disponível.
- Sintaxe JS verificada e quatro verificações automatizadas do cálculo de datas passaram. A validação visual completa no Chromium foi bloqueada pelo ambiente; não foi testado no Render nem no PostgreSQL real.

## 1.6 — Temas uniformes
Mantém os 19 identificadores de tema e as funcionalidades da 1.5. Remove imagens de fundo, unifica cores do painel e preserva cores semânticas de situação e despesas. Atualize o código completo mantendo as variáveis e o banco atuais. Recarregue com Ctrl+F5 após o deploy.
