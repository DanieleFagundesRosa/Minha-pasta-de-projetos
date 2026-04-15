# Minha-pasta-de-projetos
Questões Dissertativas
1- A ideia central é simples: tanto WORKDIR quanto  .dockerignore, ajudam a controlar o que chega na imagem e como o build é executado evitando vazamento de dados e builds desnecessariamente lentos. 
O WORKDIR define o diretório padrão dentro do cotainer  onde os comandos (RUN, COPY, CDM) etc, serão executados.
*IMPORTANCIA
Evita caminhos absolutos bagunçados ou inconsistentes.
Garante que apenas os arquivos relevantes sejam manipulados.
Reduz risco de copiar/acessar arquivos indevidos por erro de arquivo.
*SEGURANÇA
Se você organiza corretamente o diretório de trabalho, diminui a chance de copiar arquivos sensíveis por engano. (por exemplo usar o COPY ..no lugar errado).
*PERFORMANCE
Reduz o tamanho do contexto de build (menos dados sendo enviados)
Acelera o build significativamente, especialmente em projetos grandes
Diminui o cache invalido pr mudanças irrelevantes.
WORKDIR: organiza onde as coisas acontecem → reduz erros e melhora cache.
.dockerignore: controla o que entra no build → protege dados sensíveis e acelera o processo.
Reduz o tamanho do contexto de build (menos dados sendo enviados).
Acelera o build significativamente, especialmente em projetos grandes.
Diminui uso de cache inválido por mudanças irrelevantes.

2-Pelo princípio do menor privilégio, nenhuma identidade deve ter mais acesso do que o necessário e o usuário root tem acesso total irrestrito à conta.
O root ignora qualquer limitação de permissão: uma Access Key dele dá controle completo sobre todos os recursos.
Não há como restringir ou aplicar políticas granulares — qualquer uso vira um risco crítico.
Se essa chave vazar, o impacto é total (dados, infraestrutura, faturamento).
Também prejudica auditoria: não há separação clara de responsabilidades.
Em vez disso, use usuários ou roles com permissões mínimas necessárias.
O IAM é o serviço que permite governar identidades programáticas com segurança
Cria usuários, grupos e roles com permissões específicas.
Aplica políticas de acesso seguindo o menor privilégio.
Permite uso de credenciais temporárias (mais seguras que Access Keys fixas).
Facilita rotação de credenciais e auditoria de uso.
Integra com serviços para controle centralizado de acesso.
Access Key no root = acesso total sem controle → risco máximo.
IAM permite criar identidades com permissões mínimas, rastreáveis e seguras → base da governança.

3-Um Billing Alarm na AWS é um alerta configurado para avisar quando seus custos atingem um valor definido.
No Amazon Web Services, você pode usar o AWS Budgets ou o Amazon CloudWatch para:
Definir um limite de gasto (ex: $5, $10)
Receber notificações (e-mail) ao atingir ou se aproximar desse valor
O Free Tier tem limites gratuitos (horas de uso, armazenamento, etc.), mas ultrapassar esses limites gera cobrança.
O Billing Alarm ajuda porque:
Alerta antecipadamente quando você está perto de sair do gratuito
Evita surpresas na fatura
Permite ajustar ou desligar recursos antes de gerar custo
Dá visibilidade do consumo em tempo real
Billing Alarm = alerta de custo
Ajuda a não ultrapassar o Free Tier
Dá controle financeiro e evita cobranças inesperadas















