# Ficha de Acerto - Documentação

## O que é
Aplicativo de celular para o motorista lançar durante o mês as viagens,
abastecimentos, despesas e vales, e no fechamento gerar a ficha frente
e verso no mesmo modelo da folha de papel da DL Transportes,
para imprimir ou salvar em PDF.

Versão atual: 6 (dezembro de 2026)

## Arquivos do projeto
- index.html: o aplicativo inteiro (tela, estilo e lógica num arquivo só)
- icone.png: ícone do app na tela inicial do celular
- manifest.json: faz o celular tratar como aplicativo instalável
- DOCUMENTACAO.md: este arquivo

## Tecnologia
- HTML, CSS e JavaScript puro, sem biblioteca de tela
- Firebase Authentication: login por e-mail e senha
- Cloud Firestore: banco de dados na nuvem
- localStorage: cópia dos dados guardada no próprio celular
- Hospedagem: GitHub Pages
- Projeto Firebase: ficha-de-faturamento

## Login e trava de segurança
- Cada motorista tem sua conta (e-mail e senha). Os dados de um
  não aparecem para outro.
- Botões: Entrar, Criar conta e Esqueci minha senha.
- Sessão lembrada: ao abrir o app, o e-mail já vem preenchido,
  mas só entra depois de tocar no botão Entrar.
- O preenchimento automático do Google só preenche os campos,
  não entra sozinho (a tela não usa formulário de propósito).
- Trava automática: ficou mais de 1 minuto fora do app, ao voltar
  pede para tocar em Entrar de novo.
- Tecla Enter no teclado também entra.
- Botão Sair no topo encerra a sessão.

## Telas (abas)
No topo, sempre visível: Resumo do mês e Dados do mês.

Resumo do mês mostra: total de fretes, total de pedágios,
média do diesel e total de despesas / vales.

Dados do mês (cabeçalho da ficha): motorista, mês/ano,
placa cavalo, placa carreta e KM inicial do mês.

### Aba Viagens
Campos obrigatórios: data, CT-e, embarcador, origem, destino
e valor do frete. Opcionais: pedágio, chegada e saída da estadia
(o app calcula as horas de estadia no cartão da viagem).
Campo obrigatório vazio fica vermelho e o app avisa o que falta.

### Aba Abastecimentos
Obrigatórios: tipo (Diesel ou ARLA), data, posto, litros e km.
Opcionais: número da nota fiscal e valor da nota.
A lista é separada em duas colunas: Diesel de um lado, ARLA do outro.
Cada abastecimento de diesel mostra a média daquele trecho.

### Aba Despesas
Tipo Despesa ou Vale. Obrigatórios: tipo, data e valor.
Na despesa, o histórico também é obrigatório. No vale, não.

### Aba Ficha
- Gerar ficha frente e verso
- Imprimir / salvar em PDF
- Arquivar e começar novo mês
- Consultar mês anterior (histórico)

Em todas as listas, cada lançamento tem botão laranja de editar
e botão vermelho de excluir. Excluir pede confirmação.

## Regras e cálculos
- Lançamentos são ordenados por data automaticamente,
  mesmo lançando fora de ordem.
- Abastecimento no mesmo dia: ordena pelo km menor primeiro.
- Média de cada abastecimento: km rodado desde o anterior
  dividido pelos litros colocados.
- Média do resumo: km total rodado dividido pelos litros,
  sem contar os litros do primeiro abastecimento do mês.
- Arquivar o mês: só libera depois que vira o mês seguinte.
  Ex.: dezembro só arquiva em janeiro. O mês precisa estar
  no formato MM/AAAA válido (mês de 01 a 12).
- Ao arquivar, nada é apagado: o mês vai para o histórico e
  pode ser consultado e impresso depois. O mês novo começa
  limpo, mantendo motorista e placas, com KM inicial vazio.
- Arquivar o mesmo mês duas vezes atualiza, não duplica.

## A ficha gerada (modelo DL)
Frente:
- Logo DL Transportes, motorista, placa cavalo e placa carreta
- Tabela de viagens: data, embarcador, CTE, DE / PARA com a
  barra sempre centralizada, valor do frete (pedágio aparece
  embaixo do frete, quando tem). Mínimo de 17 linhas.
- DESPESAS: duas tabelas lado a lado, 8 linhas cada (até 16)
- VALES: duas tabelas lado a lado, 5 linhas cada (até 10)

Verso:
- ABASTECIMENTO CAVALO (Óleo Diesel) com caixa de KM INICIAL:
  data, posto, litros e km velocímetro. Mínimo de 28 linhas.
- ABASTECIMENTO ARLA: data, nº nota fiscal, posto, litros,
  km velocímetro e observações. Mínimo de 13 linhas.

Impressão em A4, frente numa página e verso na outra.
Se passar do mínimo de linhas, a tabela cresce.

## Como os dados são guardados
Estrutura de dados (igual no celular e na nuvem):
- cabecalho: motorista, mes, placa, placaCarreta, kmInicial
- viagens: id, data, cte, emb, origem, destino, frete,
  pedagio, chegada, saida
- abastecimentos: id, tipo, data, posto, litros, km, nota, valor
- despesas: id, tipo, data, descricao, valor
- arquivo: meses arquivados, cada um com cabecalho e as 3 listas
- excluidos: códigos dos lançamentos excluídos ou arquivados
- atualizadoEm: data/hora da última alteração

Na nuvem, cada usuário tem um documento em usuarios/{uid}
contendo tudo isso. No celular, fica em localStorage na
chave "ficha", e a chave "fichaPendente" marca se há
alteração que ainda não subiu.

## Sincronização (offline e vários aparelhos)
- Toda alteração salva primeiro no celular, depois sobe para
  a nuvem (espera 1 segundo após parar de digitar).
- Sem internet: funciona normal, o topo avisa "salvo só no
  celular" e sobe sozinho quando a internet voltar.
- Lançou em outro aparelho com a mesma conta: aparece aqui
  em tempo real, sem precisar fechar e abrir.
- Se os dois lados mudaram, o app junta as listas pelo código
  único de cada lançamento, sem duplicar e sem apagar nada.
- Lançamento excluído num aparelho não volta pelo outro
  (fica registrado na lista de excluídos).
- O status no topo mostra: Salvando na nuvem, Salvo na nuvem
  com o e-mail, ou o aviso de sem internet.

## Segurança
- Texto digitado com símbolos (como < e >) é tratado antes de
  ir para a tela, não quebra o app nem injeta código.
- A chave do Firebase que aparece no código é pública por
  natureza; quem protege os dados são as regras do Firestore,
  que devem permitir cada usuário ler e escrever só no próprio
  documento usuarios/{uid}.
- Dado guardado corrompido no celular não trava o app:
  ele começa do zero e recupera da nuvem ao entrar.

## Como atualizar o app
1. Substituir o conteúdo do index.html no GitHub e fazer commit.
2. Abrir o link com ?v=NÚMERO no final (ex.: ?v=7) para fugir
   do cache do celular.
3. Conferir o número da versão na tela de login.
4. Os lançamentos não se perdem na atualização: ficam no
   celular e na nuvem, não no código.

## Limitações conhecidas da versão 6
- Na ficha impressa cabem até 16 despesas e 10 vales;
  acima disso, o excedente não aparece na folha
  (continua salvo no app e no resumo).
- Horas de estadia aparecem no cartão da viagem,
  mas não são impressas na ficha.
- Valor da nota do abastecimento é guardado,
  mas não é impresso na ficha.
- O histórico guarda todos os meses num documento só;
  se um dia ficar grande demais para a nuvem, o app avisa
  e mantém salvo no celular.

## Histórico de atualizações até a versão 6
- Ficha frente e verso igual à folha da DL, barra DE/PARA centralizada
- Login por e-mail e senha, dados separados por motorista
- Sincronização com a nuvem, offline e entre aparelhos
- Edição e exclusão de viagens, abastecimentos, despesas e vales
- Arquivamento de mês com histórico consultável
- Média do resumo corrigida e abastecimento ordenado por km no mesmo dia
- Mês inválido barrado no arquivamento
- Login esperando o toque em Entrar, trava ao sair do app
  e fim do envio automático do preenchimento do Google. 
## Projeto futuro: manutenção do caminhão

Alerta automático de troca, usando o km que já é lançado
nos abastecimentos como quilometragem atual do veículo.
Não precisa digitar km em outro lugar.

Referência atual: Scania, com dois tipos de manutenção.

### Troca principal (a cada 45.000 km)
- Óleo do motor
- Filtro de óleo
- Filtros de combustível

### Troca intermediária (20.000 km após a principal)
- Somente os filtros de combustível

Exemplo: principal aos 500.000 km, intermediária aos
520.000 km, próxima principal aos 545.000 km.
A intermediária é ancorada na principal, não soma
20.000 km repetidamente.

Fora da primeira versão: câmbio, diferencial, graxa,
freios, pneus e manutenção da carreta.

### Como funciona
Cadastra uma vez o km da última troca principal.
O app calcula sozinho:
- Próxima intermediária: última principal + 20.000 km
- Próxima principal: última principal + 45.000 km
Intervalos editáveis, pra servir em outro caminhão.

### Alertas na tela inicial
- Verde: faltam mais de 2.000 km
- Amarelo: faltam 2.000 km ou menos, mostrar aviso
  com quantos km faltam e qual manutenção é
- Vermelho: passou do km, manutenção vencida

### Ao fazer a manutenção
Botão "Fiz essa manutenção": confirma km e data.
- Se foi a intermediária, só baixa o alerta dela
- Se foi a principal, agenda a próxima intermediária
  e a próxima principal a partir desse km
Valor gasto opcional, podendo lançar nas despesas do mês.
### Filtro de ar (a confirmar)
Intervalo ainda não confirmado neste Scania.
Item opcional e desativado na primeira versão:
quando o intervalo for confirmado, basta ativar
e informar a cada quantos km troca, sem mudar
o restante do controle.