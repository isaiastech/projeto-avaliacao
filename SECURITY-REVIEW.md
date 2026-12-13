# Relatorio de Revisao de Seguranca

Data: 2026-12-13

Escopo: sistema de login, autorizacao e recuperacao de senha.

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | src/views/admin/usuarios.php | 38-67 | Escalacao de privilegio: gerente pode alterar o proprio nivel ou o de terceiros para administrador | 9/10 |
| 2 | 🟠 HIGH | src/index.php; src/views/admin/usuarios.php | src/index.php:26-29; src/views/admin/usuarios.php:11-14 | Sessao armazena nivel/status sem revalidacao apos login, permitindo acesso apos rebaixamento ou desativacao | 9/10 |
| 3 | 🟡 MEDIUM | src/index.php | 26-29 | Ausencia de regeneracao do ID da sessao apos autenticacao, aumentando o risco de fixacao de sessao | 8/10 |
| 4 | 🟡 MEDIUM | src/views/recuperar_senha.php | 20-28 | Enumeracao de contas pela resposta diferente para e-mail existente e inexistente | 8/10 |
| 5 | 🟡 MEDIUM | src/class/data/RecuperacaoSenha.php; docker-compose.yml | src/class/data/RecuperacaoSenha.php:48-51; docker-compose.yml:29-37 | Link de recuperacao enviado por HTTP em endereco localhost e aplicacao publicada sem TLS | 7/10 |

## 1. Escalacao de privilegio por gerente

- **Severidade:** Alta
- **Arquivos:** [src/views/admin/usuarios.php](/home/isaiastech/projetos/projeto-avaliacao/src/views/admin/usuarios.php:38)
- **Evidencia:** O endpoint aceita `id`, `nivel` e `ativo` diretamente de `$_POST`. A protecao impede somente que um gerente altere uma conta que ja seja `admin`; nao impede que o gerente atribua `nivel=admin` ao proprio usuario ou a outro usuario.
- **Impacto:** Um usuario gerente pode obter privilegios administrativos completos e alterar usuarios, papeis e dados administrativos.
- **Remediacao:** Aplicar whitelist de papeis permitidos, impedir atribuicao de `admin` por gerente e centralizar validacoes de autorizacao no servidor.

## 2. Papel e status nao revalidados

- **Severidade:** Alta
- **Arquivos:** [src/index.php](/home/isaiastech/projetos/projeto-avaliacao/src/index.php:26), [src/views/admin/usuarios.php](/home/isaiastech/projetos/projeto-avaliacao/src/views/admin/usuarios.php:11)
- **Evidencia:** O login grava `usuario_id`, `nome`, `email` e `nivel` na sessao. Paginas administrativas confiam apenas em `$_SESSION['nivel']` e nao consultam o registro atualizado no banco.
- **Impacto:** Contas desativadas ou rebaixadas podem manter acesso administrativo durante uma sessao ja criada.
- **Remediacao:** Revalidar `ativo` e `nivel` no backend para operacoes sensiveis e invalidar ou renovar sessoes quando o papel ou status mudar.

## 3. Falta de regeneracao de sessao

- **Severidade:** Media
- **Arquivo:** [src/index.php](/home/isaiastech/projetos/projeto-avaliacao/src/index.php:26)
- **Evidencia:** O login adiciona os dados autenticados a sessao existente sem chamar `session_regenerate_id(true)`.
- **Impacto:** Em cenarios de fixacao ou interceptacao de cookie, um atacante pode usar o identificador conhecido para assumir a sessao autenticada.
- **Remediacao:** Chamar `session_regenerate_id(true)` imediatamente apos o login bem-sucedido e antes de armazenar dados sensiveis na sessao.

## 4. Enumeracao de contas na recuperacao de senha

- **Severidade:** Media
- **Arquivo:** [src/views/recuperar_senha.php](/home/isaiastech/projetos/projeto-avaliacao/src/views/recuperar_senha.php:20)
- **Evidencia:** E-mails existentes podem produzir "Link de recuperacao enviado para seu e-mail.", enquanto inexistentes retornam "E-mail nao encontrado.".
- **Impacto:** Permite que um atacante determine quais enderecos possuem conta no sistema.
- **Remediacao:** Usar uma mensagem identica em ambos os casos e aplicar rate limiting por origem e por endereco.

## 5. Link de recuperacao por HTTP e sem TLS

- **Severidade:** Media
- **Arquivos:** [src/class/data/RecuperacaoSenha.php](/home/isaiastech/projetos/projeto-avaliacao/src/class/data/RecuperacaoSenha.php:48), [docker-compose.yml](/home/isaiastech/projetos/projeto-avaliacao/docker-compose.yml:29)
- **Evidencia:** O link de redefinicao usa `http://localhost:8081/views/redefinir_senha.php?token=...`, e o servico web expõe `8081:80` sem configuracao HTTPS visivel.
- **Impacto:** O token de redefinicao pode ser exposto em redes nao confiaveis ou redirecionado incorretamente em uma implantacao remota.
- **Remediacao:** Gerar links a partir de uma URL HTTPS publica configuravel, habilitar TLS no proxy ou servidor web e redirecionar HTTP para HTTPS.
