# Calculadora de Rescisão CLT

[![CI](https://github.com/AstralunaProject/calculadora-rescisao-clt/actions/workflows/ci.yml/badge.svg)](https://github.com/AstralunaProject/calculadora-rescisao-clt/actions/workflows/ci.yml) [![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)

> Estime suas verbas rescisórias em qualquer modalidade de desligamento. Rápido, mobile-first, em pt-BR e sem enviar nenhum dado a servidor.

[**Abrir a calculadora →**](https://astralunaproject.github.io/calculadora-rescisao-clt/)

![Resultado de uma demissão sem justa causa com salário de R$ 3.500: saldo de salário, aviso prévio de 42 dias, 13º, férias com 1/3, descontos de INSS e o valor líquido a receber](docs/resultado.png)

<sub>Exemplo: demissão sem justa causa, salário de R$ 3.500, de 14/03/2022 a 27/11/2026, uma férias vencida. [Abrir este cálculo](https://astralunaproject.github.io/calculadora-rescisao-clt/#m=sem_justa_causa&s=3500&a=2022-03-14&d=2026-11-27&av=indenizado&f=11200&fv=1&p=on).</sub>

---

## O que calcula

| Verba | Sem justa causa | Rescisão indireta | Acordo (484-A) | Pedido de demissão | Justa causa |
|---|:-:|:-:|:-:|:-:|:-:|
| Saldo de salário | ✓ | ✓ | ✓ | ✓ | ✓ |
| Aviso prévio indenizado | ✓ | ✓ | metade | — | — |
| 13º proporcional | ✓ | ✓ | ✓ | ✓ | — |
| Férias vencidas + 1/3 (e em dobro) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Férias proporcionais + 1/3 | ✓ | ✓ | ✓ | ✓ | — |
| FGTS sobre verbas rescisórias (8%) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Multa do FGTS | 40% | 40% | 20% | — | — |
| Desconto do aviso não cumprido | — | — | — | ✓ | — |

Contrato de experiência ou por prazo determinado:

| Verba | Fim no prazo | Empresa encerra antes (art. 479) | Empregado sai antes (art. 480) |
|---|:-:|:-:|:-:|
| Saldo, 13º e férias proporcionais + 1/3 | ✓ | ✓ | ✓ |
| Aviso prévio | — | — | — |
| Indenização de metade dos dias restantes | — | ✓ | — |
| Multa do FGTS | — | 40% | — |
| Saque do FGTS | ✓ | ✓ | — |
| Seguro-desemprego | — | ✓ | — |

A indenização do art. 479 não sofre INSS, IRRF nem FGTS. No art. 480, a calculadora mostra quanto a empresa pode cobrar por prejuízo comprovado, mas não desconta automaticamente.

Detalhes que a calculadora trata:

- **Projeção do aviso indenizado** no tempo de serviço (art. 487 §1º CLT + OJ 82 SDI-1 TST), com os avos de 13º separados por ano quando a projeção entra no ano seguinte e férias integrais quando ela completa o período aquisitivo.
- **Avos de férias contados pelo período aquisitivo**, não pelo mês civil (art. 146, parágrafo único), e avos de 13º pelo mês civil com a regra dos 15 dias (Lei 4.090/62).
- **Saldo de salário no mês comercial**: mês trabalhado inteiro vale 30 dias, inclusive em fevereiro.
- **Bruto e líquido**: o valor a receber na rescisão já com INSS e IRRF de 2026 (redução da Lei 15.270/2025 incluída e dependentes considerados), separado do que é depositado na conta do FGTS, que não é pago no termo de rescisão.
- **FGTS rescisório**: 8% sobre saldo de salário, aviso indenizado (Súmula 305 TST) e 13º; férias indenizadas não entram (OJ 195 SDI-1 TST). Esse depósito soma ao saldo informado na base da multa.
- **Dois períodos de férias vencidas**: o mais antigo sai em dobro, porque o prazo concessivo dele já acabou (art. 137).
- **Adiantamento de 13º** já recebido é abatido do 13º; o que passar dele, somado ao desconto do aviso não cumprido, é compensado até o limite de um salário (art. 477 §5º CLT). Descontos nunca passam do valor das verbas.
- Observações sobre saque do FGTS e seguro-desemprego de acordo com a modalidade.

## Recursos

- **Link compartilhável**: os dados ficam depois do `#` da URL, parte que o navegador nunca envia ao servidor.
- **Copiar resumo** em texto, pronto para colar em mensagem ou e-mail.
- **Imprimir / PDF** com layout próprio para impressão.
- **Funciona offline** depois da primeira visita (service worker) e pode ser instalado como app.
- Tema claro/escuro automático, layout responsivo, `aria-live` no resultado e campos com rótulos associados.

## Privacidade

Tudo roda no seu dispositivo. Não há backend, analytics nem chamadas de rede além do carregamento dos arquivos da própria página.

## Aviso importante

É uma **estimativa simplificada**. Não considera:

- Adicionais (insalubridade, periculosidade, noturno), horas extras, comissões e médias variáveis
- Contrato a prazo com cláusula de rescisão antecipada (art. 481 CLT): nesse caso valem as regras do contrato sem prazo
- Redução da jornada no aviso trabalhado (art. 488 CLT)
- Estabilidades provisórias e verbas previstas em convenção coletiva

**Não substitui** o cálculo oficial do empregador nem orientação jurídica. Em caso de dúvida, procure um advogado ou o sindicato da sua categoria.

## Bases legais

| Regra | Norma |
|---|---|
| Aviso prévio proporcional (30 + 3 dias/ano, até 90) | Lei 12.506/2011 |
| Proporcionalidade só a favor do empregado (pedido de demissão = 30 dias) | Jurisprudência do TST |
| Projeção do aviso indenizado | CLT, art. 487 §1º; OJ 82 da SDI-1 do TST |
| Desconto do aviso não cumprido pelo empregado | CLT, art. 487 §2º |
| Compensação na rescisão limitada a um mês de remuneração | CLT, art. 477 §5º |
| Rescisão por acordo | CLT, art. 484-A |
| Rescisão indireta | CLT, art. 483 |
| Justa causa | CLT, art. 482; Súmula 171 do TST |
| 13º proporcional e regra dos 15 dias | Lei 4.090/62, arts. 1º §2º e 3º |
| Férias proporcionais | CLT, art. 146; Súmula 261 do TST |
| Férias + 1/3 constitucional | CF/88, art. 7º, XVII; CLT, arts. 130 e 142 |
| Férias em dobro | CLT, art. 137 |
| FGTS sobre aviso indenizado e 13º; férias indenizadas fora | Lei 8.036/90, art. 15; Súmula 305 e OJ 195 da SDI-1 do TST |
| Multa do FGTS | Lei 8.036/90, art. 18 §1º |
| Prazo do contrato de experiência (90 dias) e do contrato a prazo (2 anos) | CLT, art. 445 |
| Indenização na rescisão antecipada pela empresa | CLT, art. 479 |
| Multa de 40% cumulada com a indenização do art. 479 | Decreto 99.684/90, art. 14; Súmula 125 do TST |
| Indenização devida pelo empregado que sai antes | CLT, art. 480 |
| Saque do FGTS no fim do contrato a prazo | Lei 8.036/90, art. 20, IX |

## Desenvolvimento

O site é estático: `index.html`, `style.css` e módulos ES em `src/`, sem etapa de build. As regras de cálculo ficam isoladas em `src/rescisao.js` e a interface em `src/app.js`. Os tipos são escritos em JSDoc e verificados pelo TypeScript em modo `strict`.

```sh
npm install
npm run check      # typecheck + testes
```

Para abrir localmente, sirva a pasta por HTTP (módulos ES não carregam via `file://`):

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## Deploy (GitHub Pages)

**Settings → Pages → Deploy from a branch**, branch `main`, pasta `/ (root)`. A página fica em `https://<usuario>.github.io/<repo>/`.

## Roadmap

- [x] Contrato por prazo determinado e de experiência
- [x] Descontos de INSS e IRRF (tabelas de 2026)
- [ ] Médias de horas extras e comissões

Sugestões e PRs são bem-vindos.

## Licença

[MIT](LICENSE) © AstralunaProject
