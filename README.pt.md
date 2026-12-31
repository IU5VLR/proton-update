[English](README.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português** · [Русский](README.ru.md) · [日本語](README.ja.md) · [中文](README.zh.md)

# PROTON

**Uma estação FT8, FT4 e JTTY completa para Windows: receptor, transmissor, operador automático, logbook e comando pelo telefone num só programa.**

by IU5VLR · Gabriele Ciampalini

**[⬇ Baixar](https://github.com/IU5VLR/proton-update/releases/latest)** · grátis por 30 dias

[![PROTON](docs/img/cover.pt.jpg)](https://iu5vlr.github.io/proton-update/?lang=pt)

![PROTON](docs/img/radio.png)

*A tela Rádio (interface em inglês). As estações vêm de gravações públicas de teste.*

## O que é o PROTON

O PROTON é um programa para radioamadores licenciados. Você liga o transceptor ao PC com o cabo USB e o PROTON faz tudo o que uma estação de modos digitais precisa: escuta a banda, decodifica os sinais, transmite as suas respostas, sintoniza o rádio e escreve o log.

Não precisa de nenhum outro programa de modos digitais: o decodificador e o transmissor são próprios.

## O que ele faz, na prática

- **Decodifica FT8 e FT4** com receptor próprio e mostra cada estação com bandeira, país, distância e direção.
- **Faz o QSO por você, se quiser.** Em AUTO escolhe quem chamar, completa o contato e registra. Em MANUAL você clica e ele acompanha, como nos programas que você já conhece.
- **Diz quem vale a pena chamar.** A tela Classificação ordena as estações de cada período: primeiro os países novos e os outros continentes, e quem está chamando você sempre no topo.
- **Mostra onde você está sendo ouvido**, ao vivo num mapa, a partir dos relatórios públicos de recepção.
- **Não perde quem chama você.** Quem chega durante um QSO espera na fila e recebe resposta logo depois.
- **Comanda o rádio sozinho**: encontra a porta, ajusta banda, modo e frequência, e lê potência e ROE.
- **Mantém o log**: exportação ADIF e Excel, com eQSL, logbook do QRZ.com e spots no DX cluster enviados assim que o QSO é registrado.
- **Funciona pelo telefone.** Você lê um código QR e opera a estação de qualquer lugar, também em 4G e 5G, com o áudio do rádio. Nada para instalar no telefone.
- **JTTY**, o novo modo de texto livre, com registro de QSO.
- **Nove idiomas**: português, inglês, italiano, alemão, espanhol, francês, russo, japonês, chinês.

## Ele sabe quem vai responder.

A cada 15 segundos o PROTON olha para cada estação que ouve e estima a chance de o QSO se completar de verdade a partir da sua estação, hoje, nesta banda. Depois pesa quanto esse contato vale para você.

- **Em AUTO ele é o seu operador.** Chama, responde, completa e registra sozinho. Dá prioridade a quem chama de outro continente, coloca na fila quem chega durante um QSO e para de insistir quando ninguém responde.
- **Na Classificação quem manda é você.** As mesmas previsões viram uma lista ordenada, com a chance de resposta ao lado de cada indicativo. Você escolhe com um clique, e o PROTON nunca assume o comando.
- **Ele diz o porquê.** Cada sugestão vem com as razões em palavras simples: acabou de terminar um QSO, ninguém mais está chamando, país novo.

**Quando o PROTON dá um número, é isso que acontece.** Verificado em 525.742 casos de regiões e dias que ele nunca tinha visto.

| PROTON diz | 20 % | 40 % | 60 % | 80 % |
|---|:---:|:---:|:---:|:---:|
| Aconteceu | **20 %** | **38 %** | **57 %** | **77 %** |

**Duas estações chamam, uma recebe resposta.** O PROTON acerta qual 81 vezes em 100. Testado em 67.419 chamadas que ele nunca tinha visto.

![Ranking](docs/img/ranking.png)

*A tela Classificação: quem chamar agora, com a chance de resposta (interface em inglês).*

## Medido, não prometido

Rodamos o PROTON e os dois programas de FT8 mais usados sobre as mesmas gravações. **A** é o mais usado, **B** a alternativa mais conhecida. Os dois estavam ajustados para a decodificação mais sensível.

### 1. Gravações de banda real

62 períodos de 15 segundos de um conjunto público de testes de FT8, 38 deles de uma banda de 20 m lotada.

| | Mensagens decodificadas | Vantagem do PROTON |
|---|---:|---:|
| PROTON, cada período isolado | **1.836** | |
| Programa B | 1.645 | **+12 %** |
| Programa A | 1.460 | **+26 %** |
| PROTON como você usa (lembra dos períodos anteriores) | **2.038** | **+24 %** sobre B · **+40 %** sobre A |

Das mensagens decodificadas por A, o PROTON deixou passar 1,3 %. Das decodificadas por B, 3,0 %.

### 2. Sinais fracos, com verdade conhecida

600 sinais gerados em níveis exatos em ruído branco, 60 por nível.

![sensitivity](docs/img/sensitivity.png)

| Nível do sinal | PROTON | A | B |
|---|:---:|:---:|:---:|
| −21 dB | **59 / 60** | 30 / 60 | 3 / 60 |
| −22 dB | **50 / 60** | 2 / 60 | 0 / 60 |
| −23 dB | **32 / 60** | 0 / 60 | 0 / 60 |
| −24 dB | **16 / 60** | 0 / 60 | 0 / 60 |
| Metade dos sinais decodificada em | **−23 dB** | −21 dB | −20 dB |

### 3. Banda lotada, com verdade conhecida

1.200 sinais gerados, 40 por período, de muito fracos a muito fortes.

| | PROTON | A | B |
|---|:---:|:---:|:---:|
| Todos os sinais | **95,9 %** | 85,6 % | 83,6 % |
| Sinais fracos (abaixo de −15 dB) | **86 %** | 56 % | 46 % |

### O que isso significa para você

O PROTON decodifica sinais **2 dB mais fracos que A e 3 dB mais fracos que B**. Para ser decodificada pelos outros programas, a mesma estação precisaria de cerca de 60 % mais potência (A) ou do dobro da potência (B). Isso vale para a recepção: não muda a distância que o seu sinal alcança.

### Como medimos, e os limites

- Os outros programas foram usados como são distribuídos, sem modificações, nas versões incluídas no Ubuntu 24.04 LTS (dezembro de 2026). Versões mais novas podem se comportar de outra forma.
- Os sinais gerados são mensagens padrão em ruído gaussiano, com a relação sinal/ruído referida a 2500 Hz, como de costume. Bandas reais também têm desvanecimento e interferência, por isso mostramos os dois tipos de teste.
- Os seus resultados dependem da sua antena, do seu ruído e da propagação. O mês grátis serve para isso.

## O nosso transmissor funciona melhor.

Decodificar mais é metade do trabalho. A outra metade é fazer a sua chamada passar quando dez estações chamam a mesma. O PROTON cuida da transmissão por você.

- **Ele reserva a chamada.** Com Reservar, a sua chamada espera enquanto a estação está ocupada e sai assim que ela pode ouvir você.
- **Sinal limpo, no automático.** O PROTON mantém o nível de áudio sob controle para que o ALC fique onde deve, e mostra potência e ROE enquanto você transmite.
- **Ele não desperdiça nenhum período.** As respostas saem já no período seguinte, e quando um QSO termina, quem chamava você já está recebendo resposta.

| | respostas a cada 100 chamadas | |
|---|:---:|:---:|
| PROTON | **17** | |
| Programa B, configurações padrão | 10 | **+70 %** |
| Programa A, configurações padrão | 15 | **+13 %** |

Calculado a partir das taxas de resposta medidas em 172.596 chamadas reais de 13.434 estações, no mesmo período e com o mesmo sinal. Os outros dois programas estão com as configurações de transmissão padrão.

## Construído como um sistema de controle

- **Núcleo escrito em Rust**: velocidade nativa, nada mais para instalar, memória segura. A janela usa tecnologia web, por isso PC, tablet e telefone têm a mesma interface.
- **Um projeto inspirado nos sistemas de tempo real usados em carros e instalações industriais**: muitos processos pequenos, cada um com uma única tarefa, que só conversam por mensagens verificadas. Se um parar, ele é reiniciado sozinho e os outros continuam.
- **Um guardião acima de tudo**, com uma regra: na dúvida, o transmissor fica desligado. Cada transmissão tem validade, e se o programa morrer o rádio volta para recepção.
- **Feche a janela e tudo para** em menos de um segundo (0,6 s medidos).
- **Proteção do transmissor**: um limite ajustável de minutos de transmissão por hora.
- **Ligação remota criptografada** de ponta a ponta, direta entre telefone e estação.
- **Mais de 800 verificações automáticas** antes de cada versão.
- **Nenhum código tirado de outros programas**: o decodificador foi escrito do zero. As licenças de terceiros estão listadas no pacote.

![Dashboard](docs/img/dashboard.png)

*O Dashboard: o QSO em andamento e o mapa de onde você é ouvido (interface em italiano).*

<img src="docs/img/phone.png" width="300" alt="PROTON on a phone">

*A mesma estação no telefone.*

## Experimente grátis por 30 dias

1. [Baixe o instalador](https://github.com/IU5VLR/proton-update/releases/latest) e execute.
2. Ligue o rádio com o cabo USB.
3. Escreva o seu indicativo e o locator. O PROTON encontra o rádio sozinho.

É a versão completa: sem cartão de pagamento e sem cadastro. Durante a beta pública, o código de licença depois dos 30 dias também é gratuito: peça ao IU5VLR.

### O que é preciso

- Windows 10 ou 11 de 64 bits.
- Um transceptor Icom (CI-V) ou Yaesu (CAT) com USB. O PROTON é desenvolvido e testado no ar com um Icom IC-7300.
- Internet só para os mapas, os relatórios de recepção e a ligação com o telefone.

---

O PROTON é uma beta pública, não comercial, fornecida sem nenhuma garantia. Cada cópia é pessoal e não pode ser redistribuída. A transmissão é responsabilidade do operador licenciado: siga as regras do seu país, inclusive as de operação automática.

© 2026 IU5VLR · Gabriele Ciampalini
