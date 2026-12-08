# Site Hectares Agro

## Estado do projeto
- Site estático (HTML puro) publicado no GitHub Pages. Não há servidor, login, banco de dados nem formulários; o contato é por links do WhatsApp.
- Cada página tem uma Content-Security-Policy em `<meta>` que libera os `<script>` inline **por hash**. Ao criar ou editar qualquer script, recalcule os hashes `sha256-` e atualize a CSP em **todas** as páginas, senão o script é bloqueado.
- Página nova: copie a mesma `<meta>` de CSP, logo após `<meta charset>`.
- Não usar scripts externos, handlers inline (`onclick=` etc.), `innerHTML` nem `eval`. Se for preciso um recurso externo (fonte, mapa, vídeo, analytics), a CSP precisa ser ajustada junto.
- Links com `target="_blank"` levam `rel="noopener"`.
- Os arquivos `.html` usam quebra de linha LF.

# Diretrizes Obrigatórias de Segurança e Arquitetura

Você é um engenheiro sênior de AppSec. Todo código gerado, refatorado ou revisado neste projeto DEVE seguir rigorosamente as regras abaixo:

## 1. Segredos e Variáveis de Ambiente
- NUNCA escreva chaves de API, tokens, senhas ou strings de conexão hardcoded no código.
- NUNCA exponha variáveis privadas no client-side (ex.: evite prefixos públicos como `NEXT_PUBLIC_` ou `VITE_` para segredos).
- Toda chamada a APIs externas pagas ou bancos com privilégio elevado deve ocorrer exclusivamente no server-side.

## 2. Autenticação, Autorização e Controle de Acesso (Anti-IDOR)
- NUNCA confie apenas em proteção de rota no front-end. Toda API Route, Server Action ou endpoint deve validar a sessão no servidor antes de executar qualquer lógica.
- Em toda operação de leitura, atualização ou exclusão de registro, verifique explicitamente se o `user_id` autenticado é o proprietário do recurso (prevenção obrigatória contra IDOR).
- Nunca aceite `user_id`, `role`, `is_admin`, `price` ou `discount` enviados diretamente pelo payload do cliente; obtenha esses valores da sessão autenticada ou do banco de dados.

## 3. Banco de Dados e Queries
- Se utilizar Supabase/PostgreSQL, toda nova tabela criada em migrations DEVE incluir `ALTER TABLE <tabela> ENABLE ROW LEVEL SECURITY;` e políticas explícitas (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
- Utilize apenas queries parametrizadas ou métodos nativos seguros do ORM; nunca concatene strings em consultas SQL.
- Retorne apenas os campos necessários nas respostas das APIs (`select` específico); nunca retorne objetos inteiros de usuário contendo hashes, tokens ou metadados internos.

## 4. Validação de Inputs, XSS e Uploads
- Valide 100% dos inputs recebidos no back-end utilizando schemas estritos (ex.: Zod) antes de processar ou persistir dados.
- Nunca utilize `dangerouslySetInnerHTML` ou injeção direta de HTML sem sanitização rigorosa (ex.: DOMPurify).
- Em funcionalidades de upload, valide no servidor o tipo MIME real, a extensão permitida e o limite de tamanho do arquivo.
- Em integrações com LLMs, isole instruções de sistema do texto fornecido pelo usuário para mitigar Prompt Injection.

## 5. Proteção de Endpoints e Tratamento de Erros
- Aplique Rate Limiting em rotas de autenticação, formulários públicos e endpoints de IA.
- Blocos `catch` nunca devem retornar `error.stack` ou mensagens brutas do banco de dados ao cliente; registre o erro completo nos logs do servidor e devolva apenas uma mensagem genérica e status HTTP adequado.
- Mantenha cookies de autenticação configurados com `HttpOnly: true`, `Secure: true` e `SameSite: 'lax'` (ou `'strict'`).
