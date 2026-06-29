

#### clieten desconectado,

  - Foto das luzinhas
        - identifica na foto
              - equipamentos ligados ou desligados  -  revisar tomada, T, Regua se esta ligada. 
              - ONU Piscando Los.
              - conferir se os cabos estão conectados corretamente

  - Roteador resetado: 
             - podendo pedir se o nome da rede Wifi esta aparecendo 
             -  revisando se esta conectado no provedor teste

  - Conferir na Datacon se a ONU Do cliente possui Vlan - 


  Obs: Se confirma que o cliente esta desconectado. Revisar Outros clientes da caixa. Se a caixa estiver fora revisar a rede.

Seu fluxo já cobre os casos mais comuns, mas em atendimento de provedores FTTH eu acrescentaria uma árvore de diagnóstico mais completa. Isso ajuda tanto o atendente quanto uma IA a identificar rapidamente a causa.

---
# Resumo rápido para o atendente

**1. Confirmar o problema.**

**2. Consultar o sistema.**

**3. Há outros clientes da mesma caixa offline?**

* Sim → Encaminhar para Redes.
* Não → Continuar atendimento.

**4. Solicitar foto dos equipamentos.**

**5. Identificar os LEDs da ONU.**

**6. Conferir cabos e energia.**

**7. Verificar cadastro da ONU e configurações no sistema.**

**8. Conferir o roteador.**

**9. Reiniciar os equipamentos.**

**10. Resolveu?**

* Sim → Encerrar atendimento.
* Não → Abrir Ordem de Serviço ou encaminhar ao setor responsável.



# Fluxo de Atendimento - Cliente Desconectado (Fibra Óptica)

## Objetivo

Este procedimento tem como objetivo identificar a causa da falta de conexão do cliente, solucionando o problema no primeiro atendimento sempre que possível.

---

# Etapa 1 - Confirmar o problema

Antes de iniciar qualquer procedimento, confirme com o cliente:

* A internet não funciona em nenhum aparelho?
* O problema acontece apenas no Wi-Fi ou também em equipamentos que estão por cabo?
* Quando a internet parou de funcionar?
* Houve queda de energia recentemente, alguem mexendo nos postes, RGE Ou outro provedor?
* Alguém mexeu nos equipamentos?

> **Importante:** Muitas vezes o cliente informa que "está sem internet", mas na realidade apenas um celular perdeu a conexão com o Wi-Fi.

---

# Etapa 2 - Verificar o status do cliente no sistema

Antes de pedir qualquer procedimento ao cliente, consulte:

* Cliente está conectado ou desconectado? Revisando no MK See esta sem IP
* Está bloqueado? Bloqueado financeiro.
* Há outros clientes da mesma caixa (CTO) desconectados?

### Se vários clientes estiverem offline

➡️ Provavelmente trata-se de um problema de rede.

Neste caso:

* Verifique a caixa (CTO).
* Verifique a OLT.
* Caso confirmado, encaminhe para a equipe de redes.

* * Não é necessário continuar solicitando testes ao cliente.

---

# Etapa 3 - Solicitar foto dos equipamentos

Peça ao cliente uma foto onde apareçam todos os equipamentos.

Na foto verifique:

* ONU ligada?
* Roteador ligado?
* Fontes conectadas?
* Régua ou tomada energizada?
* Cabos conectados?

Caso algum equipamento esteja desligado:

Solicite que o cliente:

* confira a tomada;
* teste outra tomada;
* confira a fonte;
* ligue novamente o equipamento.

Depois confirme se voltou a funcionar.

---

# Etapa 4 - Identificar os LEDs da ONU

A ONU é o equipamento onde chega a fibra óptica.

Cada luz indica uma situação diferente.

---

## Caso 1 - Power apagado

### Significado

        A ONU está sem energia.

        ### Verificar

        * Fonte conectada.
        * Tomada funcionando.
        * Régua ligada.
        * Fonte original.

        ### Possíveis causas

        * Fonte queimada.
        * Tomada sem energia.
        * Equipamento queimado.

---

## Caso 2 - LOS piscando (vermelho)

### Significado

A ONU não está recebendo sinal da fibra.

### Solicitar ao cliente

* Conferir se o cabo da fibra está conectado.
* Verificar se alguém puxou o cabo. Somente pra você, não comenta estas coisas com o cliente
* Verificar se existe dobra muito forte na fibra. Somente pra você, não comenta estas coisas com o cliente

### No sistema

Verificar:

* Outros clientes da mesma caixa.
* Potência óptica.
* Estado da porta PON.

### Possíveis causas

* Fibra rompida.
* Conector desconectado.
* Caixa sem sinal.
* Problema na rede externa.

Normalmente será necessário atendimento técnico.



## Caso 4 - PON piscando

### Significado

A ONU está tentando registrar.

Pode indicar:

* ONU Desconfigurada (descoberta no datacon) 
* ONU COM Luz alta; (ele vai aparecer como critico, mas não esta totalmente sem luz na fibra)


---

## Caso 5 - PON aceso e Internet apagada

### Significado

Existe sinal óptico, porém não há navegação.

### Verificar

* PPPoE.
* VLAN.
* Bloqueio financeiro.
* IP recebido.

---

# Etapa 5 - Conferir o roteador

Pergunte:

* O nome da rede Wi-Fi mudou?
* A senha mudou?
* O cliente apertou o botão RESET?

Caso o nome da rede seja diferente do habitual:

Provavelmente o roteador foi restaurado para as configurações de fábrica.

Será necessário configurá-lo novamente.

---

# Etapa 6 - Conferir os cabos

Solicite que o cliente confira:

* Cabo da fibra.
* Cabo entre ONU e roteador.
* Cabo conectado na porta WAN.
* Cabos danificados.

Peça para retirar e conectar novamente os cabos.

---

# Etapa 7 - Conferências no sistema

Verifique:

* ONU Online ou Offline.
* Potência óptica.
* VLAN.
* Porta PON.
* Serial da ONU.
* Perfil aplicado.
* PPPoE.
* IP.
* Bloqueio.
* Histórico de quedas.

---

# Etapa 8 - Perguntas importantes

Pergunte ao cliente:

* Houve tempestade?
* Houve queda de energia?
* Mudou os móveis de lugar?
* Alguém mexeu nos equipamentos?
* Tem animais que podem ter mordido os cabos?
* Algum técnico esteve na residência recentemente?

Essas informações ajudam a identificar a causa rapidamente.

---

# Etapa 9 - Reiniciar os equipamentos

Se nenhuma irregularidade foi encontrada:

1. Desligar ONU.
2. Desligar roteador.
3. Aguardar aproximadamente 1 minuto.
4. Ligar primeiro a ONU.
5. Esperar todas as luzes estabilizarem.
6. Ligar o roteador.
7. Testar novamente.

---

# Etapa 10 - Quando abrir atendimento técnico

Abrir Ordem de Serviço quando:

* LOS permanecer piscando.
* Fibra rompida.
* Potência óptica fora do padrão.
* Equipamento queimado.
* Cliente continua desconectado após todos os testes.
* Problema identificado na residência.

---

