# Controle de Portaria 🚗

Controle de entrada e saída de veículos para portarias — simples, rápido e sem papel.

Sou o Ian Pinheiro, trabalhei como voluntário no Corpo de Bombeiros, e meu capitão pediu um sistema para controlar os veículos que saem e voltam. Criei esta solução genérica com ajuda de IA. Estou aprendendo a criar soluções com IA e tenho muito interesse na área — este projeto faz parte do meu portfólio de aprendizado.

> **Aviso honesto:** tudo aqui é inspiração e estudo para tentar resolver problemas reais. Não é um aplicativo terminado, não é uma solução pronta e **nada está à venda**. O link é gratuito para testar e opinar.

## O que ele faz
- Painel **"fora agora"** e **"na base"**, com o tempo de rua contando ao vivo
- **Semáforo de tempo fora**: verde abaixo de 1h, amarelo de 1h até 4h (inclusive), vermelho acima de 4h — limites ajustáveis nas Configurações
- Saída e retorno em um toque, com **destinos rápidos** (Ocorrência, Oficina, Abastecimento, Administrativo) e motorista opcional
- **Busca instantânea** por nome ou placa, filtrando as duas listas enquanto digita
- Histórico com busca e filtro por dia (hoje, ontem, escolher data)
- **Relatório do turno** pronto para imprimir e assinar, com mini gráfico de saídas por hora
- Resumo do turno pronto para copiar e colar no WhatsApp, exportação em CSV, backup e restauração em JSON
- **Proteções contra erro de toque**: confirmação com a placa antes de gravar, trava de ~1 segundo no botão, "Desfazer" por 10 segundos e PIN nas ações sensíveis (editar/remover veículo, restaurar backup, apagar dados)
- Modo escuro automático seguindo o celular (com troca manual), vibração e som discretos ao registrar (desligáveis), e instrução para adicionar à tela inicial
- Selo visível: "Funciona offline • dados só neste aparelho"

## Novidade da v2 (16/12/2026)
A v2 junta o painel que se entende de relance (semáforo + busca + destinos rápidos), as proteções contra clique errado pedidas no estudo de como oferecer o sistema a um cliente real, e o toque de modernidade dos apps atuais de controle: tema escuro, gráfico do turno, retorno tátil/sonoro e uso como app na tela inicial.

Estado honesto da construção: a tentativa de concluir esta versão no Lovable parou porque os créditos gratuitos do dia acabaram antes de ligar a tela principal — nada incompleto foi publicado. A v2 foi então concluída e testada em arquivo único (`prototipo.html`) e está **publicada** no link gratuito de teste (o mesmo link da bio do @usa.developer, na seção "Testar" abaixo): as regras foram verificadas por testes automáticos (duração 08:00→10:15 = "2h 15min"; semáforo nas fronteiras 59min verde, 60min amarelo, 240min amarelo, 241min vermelho; saída duplicada bloqueada; remover veículo fora bloqueado; desfazer apaga/reabre o movimento; PIN errado bloqueia a ação; backup inválido é recusado).

## Como funciona (para quem está avaliando)
- Cada veículo tem um estado: na base ou fora. Registrar saída cria um movimento aberto com o horário atual; registrar retorno fecha esse movimento e calcula a duração (retorno − saída).
- O tempo fora é sempre calculado a partir dos horários salvos: minutos totais = diferença em milissegundos ÷ 60.000, exibido como "2h 15min" ou "45min".
- O semáforo compara os minutos fora com os limites configurados: abaixo do 1º limite = verde; do 1º limite até o 2º limite, inclusive = amarelo; acima do 2º limite = vermelho. Com os limites padrão (1h e 4h): 59min verde, 60min amarelo, 240min amarelo, 241min vermelho.
- Um veículo que já está fora não pode registrar outra saída, e a lista impede remover veículo fora da base.
- As regras puras ficam separadas da interface no código (funções de registrar saída/retorno, desfazer, semáforo e PIN), o que permite testar cada regra isolada — foi assim que os testes acima rodaram.
- O gráfico do relatório conta as saídas de hoje por hora (0h–23h) e desenha barras proporcionais à hora com mais saídas.

## Privacidade
Produto genérico e independente, sem vínculo com nenhum órgão. Os dados (placas, nomes, histórico) ficam **só no aparelho** de quem usa, no armazenamento do navegador — nada vai para servidor, sem cadastro e sem login. Demonstrações usam dados fictícios ("Viatura Exemplo 01", placa fictícia "ABC1D23").

## Testar
Versão gratuita no link da bio do meu Instagram: [@usa.developer](https://www.instagram.com/usa.developer/)

## Arquivos
- `prototipo.html` — aplicativo completo em arquivo único (HTML + CSS + JavaScript comentado, dados só no navegador)
