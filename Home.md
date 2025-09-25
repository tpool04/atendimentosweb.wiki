# Checklist de Funcionalidades Desenvolvidas
## Autenticação e Login
 Login de usuário com CPF e senha
 Validação de campos obrigatórios no formulário de login
 Exibição de mensagens de erro para login inválido
## 2FA (Autenticação em Duas Etapas)
 Geração e exibição de QR Code para ativação do 2FA (Google Authenticator)
 Fluxo de ativação do 2FA com confirmação de código
 Validação do código 2FA no login
 Modal para digitação do código 2FA
 Controle para exibir/ocultar botão “Ativar 2FA” conforme status do usuário
 Atualização automática do status do 2FA após ativação
## Cadastro e Consulta de Cliente
 Consulta dos dados do cliente logado
 Edição dos dados do cliente
 Exibição dos dados de endereço do cliente
## Atendimentos
 Consulta de atendimentos do cliente
 Cadastro de novos atendimentos
 Edição e exclusão de atendimentos
 Reagendamento de atendimentos
## Integração com Backend
 Consumo de endpoints REST para autenticação, clientes e atendimentos
 Envio de headers corretos (Content-Type, [Authorization]
 Conversão correta de payloads (inteiros, strings)
 Tratamento de CORS
## Segurança
 Armazenamento seguro do token JWT no localStorage
 Proteção de rotas para usuários autenticados
 Logout e limpeza de dados sensíveis
## UX/UI
 Feedback visual para operações (spinners, alerts, badges)
 Mensagens de sucesso e erro claras para o usuário
 Layout responsivo com Bootstrap