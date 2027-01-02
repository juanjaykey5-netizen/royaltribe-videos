# Estilos usados (financas + biblia). Uma linha por video, a mais nova no fim.
# REGRA DO JUAN: cor, fonte e musica NAO repetem por pelo menos 7 videos seguidos (financas e biblia contam juntos); voz so entre as 4 em portugues (Keren, Roberta, Diego, Will-PT) e nao repete nos ultimos 3; estilo nao repete nos ultimos 3.
# Antes de produzir: python3 tools/escolher_estilo.py fin|bib (sorteia o que esta livre). Depois de produzir: python3 tools/escolher_estilo.py registrar SISTEMA ESTILO FORMATO ASSUNTO COR FONTE VOZ MUSICA
# Spec: "theme": COR, "font": FONTE; voz = voiceId do vidiq_voiceover_generate; musica = audio/music_<MUSICA>.mp3. Nao reutilize nada acima dentro da janela.
# CARROSSEIS (sistema car): python3 tools/escolher_estilo.py car (estilo: padrao|jornal|poster|quiz; nao repete nos ultimos 3 carrosseis; cor e fonte seguem a janela de 7). Gerador: make_carousel_fin.py (padrao) ou make_carrossel_estilos.py (jornal|poster|quiz).
# formato: AAAA-MM-DD | sistema (fin|bib) | estilo | formato do roteiro | assunto | cor | fonte | voz | musica   (? = nao registrado)
2026-11-25 | bib | padrao | versiculo + reflexao | Salmos 46:1 | ? | ? | ? | ?
2026-11-25 | bib | padrao | curiosidade | Genesis 3:6 (fruto, nao maca) | ? | ? | ? | ?
2026-11-25 | fin | padrao | explicativo | credito do zero nos EUA | ? | ? | ? | ?
2026-11-25 | fin | padrao | explicativo | fundo de emergencia | ? | ? | ? | ?

2026-11-25 | car | padrao | 3 erros | score de credito | grafite | oswald | - | -
2026-11-25 | car | padrao | alerta + checklist | cobranca de dividas (CFPB/FTC) | oceano | merriweather | - | -
2026-11-26 | car | carrossel-foto | pergunta + mito x realidade | por onde comecar a ler a Biblia (C01) | ameixa | montserrat | - | -
2026-11-26 | fin | padrao | mito x fato | Black Friday: juros diferidos e protecao do cartao | esmeralda | montserrat | Keren | dream
2026-11-27 | car | padrao | problema + 3 passos + checklist | retencao de imposto (IRS Tax Withholding Estimator / W-4) | por-do-sol | nunito | - | -
2026-11-27 | bib | mito | curiosidade | Jonas 1:17 grande peixe (nao baleia) | aljava | fira | Will-PT | jazz
2026-11-28 | car | carrossel-foto | afirmacao + mito x texto | Deus ajuda quem se ajuda nao esta na Biblia / Salmos 121:1-2 (C02) | menta | archivo | - | -
2026-11-28 | fin | cinetico | 3 erros comuns | contestar erro no relatorio de credito (CFPB) | royal | crimson | Diego | lofi
2026-11-29 | car | poster | mito x fato | remessas para o Brasil: direitos (CFPB) | lavanda | poppins | - | -
2026-11-29 | bib | quiz | versiculo + reflexao | Isaias 41:10 (nao temas) | rosa-fofo | anton | Roberta | groove
2026-11-30 | car | carrossel-foto | cena + mito x texto | Ester: coragem na hora certa, Ester 4:14 (C03) | grafite | dmsans | - | -
2026-11-30 | fin | padrao | 3 passos | credito do zero nos EUA (refacao: 3 jeitos) | oceano | oswald | Keren | bright
2026-12-01 | car | padrao | fatos FTC + checklist | golpes impostor (FTC) | ameixa | merriweather | - | -
2026-12-01 | bib | mito | curiosidade (mito x texto) | Rute 1:4,16 e 4:17 (Rute moabita, lealdade) | esmeralda | montserrat | Will-PT | drive
2026-12-02 | car | carrossel-foto | afirmacao + mito x texto | armadura de Deus nao se veste sozinha, Efesios 6:13 (C04) | por-do-sol | nunito | - | -
2026-12-02 | fin | cinetico | mito x fato | salario nao conta no score (myFICO) | menta | fira | Diego | pulse
2026-12-03 | bib | quiz | curiosidade (quiz) | Genesis 7:2-3 Noe: sete e sete (nao so dois de cada) | aljava | archivo | Roberta | warm
2026-12-04 | fin | padrao | pergunta + calculo + 3 passos | reserva de emergencia (refacao) | royal | crimson | Keren | calm
2026-12-04 | car | carrossel-foto | mito x texto + 52 dias | Neemias 6:15 e 4:6: muro construido junto (C05) | lavanda | poppins | - | -
2026-12-05 | bib | mito | 3 passos de aplicacao | Proverbios 15:1 (resposta branda) | rosa-fofo | anton | Will-PT | dream
2026-12-09 | car | carrossel-foto | mito x texto + versiculo | Filipenses 4:6-7: nao termina em nao se preocupe (V07) | grafite | dmsans | - | -
2026-12-09 | bib | cinetico | curiosidade (contexto) | Filipenses 4:6-7 (nao estejais inquietos; Paulo e suas prisoes, Fp 1:13) | oceano | dmsans | Diego | jazz
2026-12-10 | fin | quiz | quiz + alerta + checklist | seguro FDIC: quanto do dinheiro no banco e protegido | ameixa | oswald | Roberta | lofi
2026-12-10 | car | carrossel-foto | mito x texto + versiculo | Efesios 2:8-9: graca e dom, nao premio (C08) | esmeralda | merriweather | - | -
2026-12-11 | car | padrao | metodo x metodo + compare | dividas: bola de neve x avalanche (CFPB) | por-do-sol | montserrat | - | -
2026-12-12 | fin | padrao | alerta + cálculo + 3 passos | overdraft: tarifa por saldo insuficiente e como cancelar a autorização (CFPB) | menta | nunito | Keren | groove
2026-12-12 | car | carrossel-foto | mito x texto + versiculo | Debora juiza de Israel, Juizes 4:4-5 (C09) | royal | fira | - | -
2026-12-13 | car | carrossel-padrao | regra + 3 passos + checklist | ITIN: vencimento por falta de uso e renovacao (IRS) | lavanda | montserrat | - | -
2026-12-14 | fin | mito | mito x fato | cartão: pagar só o mínimo e saldo no score (CFPB) | rosa-fofo | archivo | Will-PT | bright
2026-12-14 | car | carrossel-foto | mito x texto + versiculo | Pai Nosso: o que vem antes do pao, Mateus 6:9-13 (C10) | grafite | crimson | - | -
2026-12-15 | car | carrossel-padrao | alerta + 3 passos + checklist | saldo em apps de pagamento x FDIC (CFPB/FDIC) | oceano | merriweather | - | -
2026-12-15 | bib | cinetico | curiosidade (singular x plural) | Galatas 5:22-23 (fruto do Espirito no singular) | aljava | poppins | Diego | drive
2026-12-16 | fin | quiz | quiz + passo + alerta | congelamento de crédito grátis nos EUA (FTC/USAGov) | ameixa | anton | Roberta | pulse
2026-12-17 | car | padrao | carrossel-padrao | regra + prazo + checklist | imposto estimado 1099: 4a parcela em 15/01/2027 (IRS) | ameixa | dmsans | - | -
2026-12-18 | fin | padrao | alerta + exemplo de calculo + lista + pergunta | FDIC: o que o selo nao cobre (investimentos, cofre; exemplo 300 mil) | esmeralda | dmsans | Keren | warm
2026-12-19 | car | padrao | alerta + 4 passos + checklist | erros no relatorio de credito: contestar (FTC) | grafite | oswald | - | -
2026-12-20 | fin | mito | mito x fato + calculo + checklist | fechar cartao antigo e score (myFICO/Experian) | por-do-sol | nunito | Will-PT | calm
2026-12-20 | car | carrossel-foto | mito x texto + versiculo | 5 salmos de gratidao: tambem nos dias dificeis; refrao do Salmo 136 (C13) | menta | fira | - | -
2026-12-21 | bib | cinetico | versiculo + reflexao | Eclesiastes 3:1 (tempo para todo o proposito) | royal | montserrat | Diego | dream
2026-12-21 | car | padrao | alerta + 3 passos + checklist | compre agora pague depois: multa, overdraft, disputas e credito (CFPB/FTC) | oceano | merriweather | - | -
2026-12-22 | fin | quiz | quiz + 2 fatos + alerta + CTA | atraso na fatura: 30 dias para o relatorio de credito (Experian/myFICO) | lavanda | archivo | Roberta | jazz
2026-12-22 | car | carrossel-foto | mito x texto + versiculo | Salmo 121: pergunta no v1, resposta no v2; guardara (C14) | rosa-fofo | crimson | - | -
2026-12-23 | bib | padrao | curiosidade (palavra grega) | Lucas 2:7 estalagem x aposento (katalyma, Lc 22:11) | aljava | poppins | Keren | lofi
2026-12-24 | fin | mito | mito x fato + 3 passos + custos/riscos + CTA | credito sem historico nos EUA: nao e score ruim; como comecar (CFPB/myFICO) | ameixa | anton | Will-PT | groove
2026-12-26 | fin | cinetico | alerta + 3 passos + fonte FTC + CTA | golpe do falso banco: banco nunca manda transferir; verificar por numero conhecido (FTC) | esmeralda | dmsans | Diego | bright
2026-12-28 | fin | quiz | quiz + 2 fatos + alerta + CTA | cobrador de dívidas: 30 dias para contestar por escrito; horário das ligações (CFPB/FTC) | grafite | oswald | Roberta | drive
2026-12-30 | fin | padrao | alerta + 3 passos + custos/riscos + CTA | cotar financiamento em 14 a 45 dias conta como 1 consulta no score (CFPB/myFICO) | por-do-sol | nunito | Keren | pulse
2026-12-30 | car | carrossel-padrao | mito x texto + versiculo | 1 Timoteo 6:10: amor do dinheiro, nao o dinheiro (ARC nao conferido online) | menta | fira | - | -
2026-12-31 | bib | mito | versiculo + reflexao | Salmos 23:1-2 o Senhor e o meu pastor | royal | montserrat | Will-PT | warm
2027-01-01 | bib | cinetico | historia em 6 cenas | Daniel 6:10,16,22 (Daniel e a cova dos leoes) | oceano | merriweather | Diego | calm
2027-01-02 | fin | quiz | quiz + 2 fatos + alerta + CTA | utilizacao do limite do cartao: menor e melhor; pagar antes do fechamento (myFICO) | lavanda | archivo | Roberta | dream
2027-01-02 | car | carrossel-padrao | mito x texto + versiculo | Genesis 3:3/3:6: fruto do Eden nao e maca (ARC bible.com) | rosa-fofo | crimson | - | -
