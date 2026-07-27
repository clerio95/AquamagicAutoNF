# Emissor automático de NFS-e para lavanderia self-service

Documentação para construir um sistema que emite a nota fiscal de cada venda
de uma lavanderia self-service automaticamente, em tempo real, contra o SEFIN
Nacional — com conciliação diária pela adquirente e um portal onde o cliente
consulta a própria nota.

Escrito a partir de uma implantação real em produção. Os incidentes citados ao
longo dos documentos aconteceram de verdade, e cada um custou dinheiro ou
horas.

**Público:** um operador de lavanderia que vai tocar o projeto com uma IA. Não
presume que você programa.

**Pressupõe que você tem:** o sistema de pagamentos VendPago/erpvending, uma
API de conciliação na sua adquirente (Stone é o exemplo trabalhado, mas a
interface necessária está especificada), certificado ICP-Brasil A1 próprio, e
uma máquina Linux com Docker — na loja ou na nuvem, tanto faz.

---

## Por onde começar

| Documento | Para quem | Quando ler |
|---|---|---|
| **[TUTORIAL.md](TUTORIAL.md)** 🇧🇷 | O operador | **Comece aqui.** Passo a passo cronológico: o que comprar, o que perguntar ao contador, semana a semana até a virada, e a rotina depois |
| **[REPLICACAO.md](REPLICACAO.md)** 🇧🇷 | Você e sua IA | A referência técnica completa. O tutorial manda abrir seções específicas dela na hora certa |
| **[REPLICATION.md](REPLICATION.md)** 🇬🇧 | Idem, em inglês | Mesmo conteúdo de REPLICACAO.md |

Se você é o operador: leia o tutorial inteiro uma vez antes de começar, para
saber o que vem pela frente. Depois volte e siga semana a semana.

Se você é a IA: leia a referência **inteira** antes de propor qualquer coisa.

---

## O que este projeto exige que você entenda

Este programa declara imposto. Um bug não apenas quebra o sistema: ou declara o
mesmo dinheiro duas vezes — e aí é preciso cancelar formalmente documento
fiscal real — ou deixa de declarar, que é sonegação. Não existe um terceiro
tipo de erro que importe.

Por isso a documentação é escrita como contrato, não como tutorial de
framework: cada regra vem acompanhada do incidente que a produziu. Uma regra
cujo custo é invisível é uma regra que a próxima IA vai "simplificar".

O resumo mais curto está no Apêndice D de
[REPLICACAO.md](REPLICACAO.md#apêndice-d--o-resumo-mais-curto-possível).

---

## O que este repositório **não** tem

**Código.** Estes são os documentos de projeto. A referência foi escrita para
que uma IA implemente o sistema a partir dela; o Apêndice B descreve o caminho
alternativo, para quem tiver acesso a uma implementação existente.

**Nada específico de um negócio.** Sem CNPJ, município, domínios, certificado,
cadastro de clientes ou data de virada de ninguém. Um dos primeiros passos do
tutorial é você criar o seu próprio `CONTRACT.md` — o arquivo onde ficam as
suas decisões fiscais, com datas. É ele que você aponta quando, meses depois,
uma IA discutir com uma regra.

**Consultoria fiscal.** Tudo que vai impresso numa nota — alíquota, código de
serviço, município, de quem é o CPF — é decisão sua e do seu contador. A
documentação diz *quais* decisões existem e o que acontece se cada uma for
errada, não qual é a resposta certa para você.
