# Missão Conexão — A viagem da mensagem

Jogo educacional para o 8º ano do Ensino Fundamental. Ao enviar uma foto da escola ao servidor de uma feira de ciências, os estudantes exploram endereçamento IP, encaminhamento de pacotes e comunicação entre redes.

[**Abrir o jogo**](https://andrejds01.github.io/trabalho_redes/)

## Usar na escola

O jogo pode ser usado individualmente ou em dupla, no navegador, sem login. São nove rodadas distribuídas em três fases. Ao final, é possível salvar o comprovante em imagem ou usar a função de impressão do navegador para gerar um PDF.

Se o professor solicitar o envio pelo formulário final, use somente a turma e um código pedagógico combinado com ele. Para o nome exibido no comprovante, é possível usar um apelido ou o código da atividade.

## Privacidade dos resultados

- O jogo guarda o progresso e o nome informado para o comprovante no armazenamento local do navegador. Em um dispositivo compartilhado, use **Fazer uma nova aventura** para limpar esse progresso.
- O envio é opcional. Ao clicar em **Enviar resultado ao professor**, o formulário envia turma, modalidade, código, pontuações e um identificador de envio ao Apps Script. A planilha também registra data e hora. O nome digitado para o comprovante fica fora desse formulário.
- A planilha da versão oficial é de acesso restrito. O endereço de envio aceita registros sem autenticação, por isso os dados recebidos devem ser tratados como registros de atividade, sujeitos a verificação pelo professor.
- Use códigos sem nome completo, e-mail, matrícula ou outros identificadores pessoais. Ao abrir o vídeo introdutório, o navegador carrega conteúdo do YouTube.

## Adaptar e contribuir

O código do jogo está em [`docs/index.html`](docs/index.html). Para experimentar uma adaptação, faça um *fork* e abra esse arquivo no navegador. **Antes de testar o formulário ou distribuir uma cópia, remova o envio de resultados ou troque a constante `resultsEndpoint` pelo endereço de uma implantação do Apps Script sob seu controle.** O endereço configurado na versão oficial grava na planilha do projeto original.

Use as [Issues](https://github.com/andrejds01/trabalho_redes/issues) para propor melhorias ou relatar problemas. Para sugerir uma alteração no código, faça um *fork*, crie uma branch e envie um *pull request* explicando o que mudou e como você testou. Use dados fictícios em exemplos, capturas e testes. As propostas são revisadas antes de entrar na versão oficial.

## Autoria e licença

O código original em HTML, CSS e JavaScript e a documentação de software original deste repositório são disponibilizados por André José de Souza sob a [licença MIT](LICENSE). Ao redistribuir o código ou partes substanciais dele, preserve o aviso de autoria e o texto da licença.

A licença do código exclui o vídeo incorporado, sua miniatura, materiais acadêmicos e quaisquer outros recursos de terceiros, ainda que estejam vinculados ou embutidos no HTML. Esses materiais seguem as permissões dos respectivos titulares. Para redistribuir uma cópia do HTML com esses recursos, verifique as permissões aplicáveis ou substitua-os por recursos que você possa redistribuir.
