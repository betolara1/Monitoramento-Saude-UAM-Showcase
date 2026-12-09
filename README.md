<div align="center">

# 🏥 Monitoramento de Saúde (DCNT)

### Acompanhamento de pacientes com hipertensão e diabetes para unidades de saúde, com lembretes de medicamento pelo WhatsApp

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-bot-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)

> 🔒 **Código privado**: o sistema guarda dados de saúde de pacientes. Este repositório apresenta o projeto: problema, solução, arquitetura e telas. Posso demonstrar o código em entrevista.

</div>

---

## 📸 Telas

| Painel geral | Prontuário do paciente |
|---|---|
| ![Painel](assets/dashboard-geral.png) | ![Prontuário](assets/paciente-prontuario.png) |

| Risco cardiovascular | Medicamentos |
|---|---|
| ![Risco](assets/calculadora-risco.png) | ![Medicamentos](assets/gestao-medicamentos.png) |

> Telas com dados de teste.

---

## 🎯 Problema

Desenvolvido com estudantes de Medicina da **Universidade Anhembi Morumbi (UAM)**. Nas unidades de saúde, o acompanhamento de pacientes com **doenças crônicas não transmissíveis** (hipertensão e diabetes) ficava espalhado em fichas e planilhas. Era difícil ver a evolução de cada paciente, calcular o risco cardiovascular e garantir que os remédios fossem tomados no horário.

## 💡 Solução

Um sistema web que centraliza o acompanhamento do paciente e um serviço em Node.js que **avisa o paciente pelo WhatsApp e por notificação** na hora de cada medicamento.

- **Prontuário:** doença, histórico familiar, profissionais responsáveis, consultas com pressão, glicemia, peso, altura, IMC e estado emocional, e acompanhamento feito em casa.
- **Risco cardiovascular** calculado e guardado por paciente.
- **Exames** com anexo de arquivos.
- **Medicamentos** com frequência e horários; o serviço de lembretes calcula os horários do dia e envia a mensagem 15 minutos antes, sem repetir.
- **Equipe e território:** profissionais de saúde, micro-áreas dos agentes comunitários e atribuição de pacientes.
- **Análises estatísticas** e **log de acessos** por usuário.

---

## 🏗️ Arquitetura

```mermaid
graph TD
    U["👩‍⚕️ Profissional de saúde<br/>(navegador)"] --> P["Páginas PHP<br/>prontuário, consultas, exames"]
    P <--> DB[("MySQL<br/>pacientes, consultas,<br/>medicamentos, logs")]
    N["⏱️ Serviço Node.js<br/>roda a cada minuto"] --> DB
    N --> W["WhatsApp<br/>(venom-bot)"]
    N --> WP["Web Push<br/>(service worker)"]
    W --> PAC["📱 Paciente"]
    WP --> PAC
```

### Decisões técnicas

- **Lembretes fora do PHP:** um processo Node.js separado cuida do agendamento, para não depender de requisição do navegador.
- **Janela de 15 minutos e registro de envio** para nunca mandar o mesmo lembrete duas vezes.
- **Dois canais de aviso:** WhatsApp e notificação push no navegador.
- **Validação de CPF e e-mail duplicados** no cadastro e controle de acesso por perfil.

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Back-end | PHP · MySQL |
| Front-end | HTML · CSS · JavaScript · Bootstrap |
| Lembretes | Node.js · Express · venom-bot (WhatsApp) · web-push |
| Integrações | ViaCEP |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>
