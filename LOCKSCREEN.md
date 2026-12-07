# Tela de bloqueio
## Painel de autenticação
Referência: desenho do usuário nesta conversa.
- Relógio e data no topo.
- Painel central translúcido: foto circular à esquerda, nome à direita e senha abaixo.
- Dots animados rapidamente com efeito de blur; nunca mostrar senha em texto.
- Frase inferior personalizável (proposta).
- Navegação lateral por arraste do mouse.

## Painel musical
Capa, título, artista, progresso e controles de reprodução. Letra sincronizada é opcional, dependente da disponibilidade de uma fonte compatível. Retorno ao painel de autenticação por gesto lateral.

## Segurança e implementação
Começar com Hyprlock funcional. Avaliar Quickshell para a versão avançada apenas com protocolo real de bloqueio de sessão e autenticação PAM. Um overlay comum não é um bloqueio seguro. Não registrar senhas, nem transmiti-las a scripts externos. Testar múltiplos monitores, suspensão, senha incorreta e falhas do processo de bloqueio antes de substituir a solução inicial.

## Animações propostas
Entrada suave; erro com feedback visual; transição horizontal entre painéis; saída apenas após autenticação bem-sucedida. A viabilidade de todos os efeitos ainda precisa ser validada.
