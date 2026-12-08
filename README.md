# Magnetismo — apresentação em reveal.js

**Instituição:** Instituto Federal de Educação, Ciência e Tecnologia de Goiás  
**Professor:** Lucas Hoffmann Greghi Kalinke  
**Alunos:** Jean Carlos e José Gabriel


Apresentação acadêmica em português brasileiro, construída com [reveal.js](https://revealjs.com/), com notas do apresentador integradas ao plugin Speaker Notes.

## Abrir

- Abra **index.html** em um navegador com acesso à internet.
- Use as setas ou a barra de espaço para navegar.
- **F**: tela cheia.
- **S**: abre a janela do apresentador com as notas do slide atual.
- **Esc**: visão geral dos slides.
- **O**: visão geral (overview).
- **?**: ajuda com os atalhos.

A apresentação usa reveal.js e fontes hospedadas em CDN/Google Fonts, além de imagens externas. Portanto, é necessária conexão com a internet para carregar todos os recursos. Os diagramas de BCS, momentos eletrônicos, Meissner, o gráfico de temperatura (slide 07) e o laço de histerese estão embutidos no HTML. As figuras 20.11–20.13 de domínios magnéticos são SVGs locais na pasta `assets/`, sem dependência de serviços externos.

## Publicar com GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch **main** e a pasta **/(root)**.
4. Salve. O GitHub Pages publicará o arquivo `index.html` na URL exibida na própria página de configurações.

## Organização

```
.
├── index.html   # Slides reveal.js + notas do apresentador
├── assets/
│   ├── callister-20.11.svg  # Domínios magnéticos e parede
│   ├── callister-20.12.svg  # Parede de Bloch
│   └── callister-20.13.svg  # Magnetização sob campo aplicado
└── README.md    # Instruções, fontes e créditos
```

## Base bibliográfica

O conteúdo conceitual foi estruturado prioritariamente a partir dos três PDFs enviados para a apresentação:

- **Callister; Rethwisch** — excerto das seções 20.6 e 20.7, páginas impressas 751–754: influência da temperatura, temperaturas de Curie e Néel, domínios e histerese.
- **Cullity; Graham** — *Introduction to Magnetic Materials*, 2ª ed., IEEE Press, 2009. O PDF enviado contém os capítulos 3–7 e 13–16: momentos magnéticos eletrônicos, diamagnetismo, paramagnetismo, ferro/antiferromagnetismo, anisotropia, materiais magnéticos macios e duros e propriedades magnéticas dos supercondutores.
- **PDF de Supercondutividade** — capítulos VII–X: interação elétron–rede, fônons, pares de Cooper, teoria BCS e propriedades do estado supercondutor.

As notas de apresentação também estão em cada slide e foram escritas como texto contínuo, pronto para leitura.

As figuras 20.11, 20.12 e 20.13, fornecidas em SVG para o slide 09, foram mantidas como arquivos vetoriais locais, com remoção dos fundos brancos e adaptação das cores para o tema escuro. A sequência ilustra os domínios vizinhos, a parede de Bloch e a evolução da magnetização sob campo aplicado.

## Complementação externa

Fontes consultadas para exemplos de aplicações e explicações complementares:

- [Harvard Natural Sciences — Meissner Effect](https://sciencedemonstrations.fas.harvard.edu/presentations/meissner-effect): demonstração com YBCO e nitrogênio líquido.
- [IEEE Spectrum — The World's Most Powerful MRI Takes Shape](https://spectrum.ieee.org/the-worlds-most-powerful-mri-takes-shape): magneto supercondutor de pesquisa para ressonância magnética.
- [TME Brazil — Supercondutividade: aplicações e perspectivas](https://www.tme.com/br/pt/news/library-articles/page/78582/supercondutividade-aplicacoes-e-perspectivas/): panorama de aplicações e limitações tecnológicas.

## Créditos das imagens de fundo

As imagens abaixo são carregadas diretamente dos sites de origem; não foram copiadas para este repositório:

- **Slide 00 — Demonstração de levitação de supercondutor:** [Ainur physicist — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Magnet_levitating_on_top_of_superconductor_cooled_by_liquid_nitrogen.jpg), 4.048 × 3.036 px, CC BY 4.0.
- **Magneto supercondutor de ressonância magnética:** [IEEE Spectrum](https://spectrum.ieee.org/the-worlds-most-powerful-mri-takes-shape).
- **Slide 01 — Campo magnético visualizado com limalhas de ferro:** [Timovn — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Visualisation_magnetic_field.jpg), 4.160 × 3.120 px, CC BY 4.0.
- **Slide 02 — Representação histórica do spin eletrônico:** [Vysotsky — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ElectronSpinLeiden2017.jpg), 5.472 × 3.648 px, CC BY-SA 4.0.
- **Slide 06 — Vetor de magnetização em eixos cristalográficos cúbicos:** [INSA-4GP-gr4bis — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Vecteur_d%27aimantation_%28M%29_dans_un_rep%C3%A8re_cristallographique_pour_un_r%C3%A9seau_cubique.jpg), 1.760 × 1.092 px, CC BY-SA 4.0.
- **Slide 09 — Micrografia de domínios em granada de ferro-bismuto:** [DMGualtieri — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Magnetic_stripe_domains.jpg), 640 × 480 px, CC BY-SA 3.0.
- **Núcleos de transformadores com aço elétrico:** [GNEE Electric — Electrical Steel Transformer Cores](https://www.chinasiliconsteel.com/Content/uploads/2023979243/20230525172502022a5c11a2db4ec3accc0ac0a121891a.jpg?size=550x0).

As imagens são usadas como fundos ilustrativos e mantêm seus créditos nos respectivos sites. Para redistribuição comercial ou publicação fora do contexto acadêmico, confirme as licenças junto aos titulares ou substitua-as por imagens com licença compatível.


## Imagens de fundo por slide — Wikimedia Commons

Os 25 slides usam 25 imagens de fundo distintas. A lista abaixo segue a nova ordem da apresentação, considerando a capa como slide 00. As páginas indicadas identificam autoria, origem e licença de cada arquivo.

- Slide 00 — [Demonstração de levitação de supercondutor](https://commons.wikimedia.org/wiki/File:Magnet_levitating_on_top_of_superconductor_cooled_by_liquid_nitrogen.jpg)
- Slide 01 — [Visualização de campo magnético](https://commons.wikimedia.org/wiki/File:Visualisation_magnetic_field.jpg)
- Slide 02 — [Representação histórica do spin eletrônico](https://commons.wikimedia.org/wiki/File:ElectronSpinLeiden2017.jpg)
- Slide 03 — [Tipos de magnetismo](https://commons.wikimedia.org/wiki/File:Types_of_Magnetism.jpg)
- Slide 04 — [Experimento de levitação diamagnética](https://commons.wikimedia.org/wiki/File:Diamagnetism_levitation_simple_experiment.jpg)
- Slide 05 — [Domínios ferromagnéticos em padrão espiral de Fe60Al40](https://commons.wikimedia.org/wiki/File:Ferromagnetic_domains_in_spiral_pattern_for_Fe60Al40.jpg)
- Slide 06 — [Vetor de magnetização em eixos cristalográficos cúbicos](https://commons.wikimedia.org/wiki/File:Vecteur_d%27aimantation_%28M%29_dans_un_rep%C3%A8re_cristallographique_pour_un_r%C3%A9seau_cubique.jpg)
- Slide 07 — [Oxigênio líquido em um campo magnético](https://commons.wikimedia.org/wiki/File:Liquid_oxygen_in_a_magnet.jpg)
- Slide 08 — [Temperatura de Curie](https://commons.wikimedia.org/wiki/File:Curie_temp1.PNG)
- Slide 09 — [Domínios magnéticos em faixas](https://commons.wikimedia.org/wiki/File:Magnetic_stripe_domains.jpg)
- Slide 10 — [Ciclos de histerese B–H](https://commons.wikimedia.org/wiki/File:B-H_loops.png)
- Slide 11 — [Magnetização ferromagnética, domínios e histerese](https://commons.wikimedia.org/wiki/File:Ferromagnet_magnetization_and_magnetic_domains_and_hysteresis.svg)
- Slide 12 — [Corte de magneto supercondutor](https://commons.wikimedia.org/wiki/File:Superconducting_magnet_cutaway_2.jpg)
- Slide 13 — [Fio para magnetos supercondutores do ITER](https://commons.wikimedia.org/wiki/File:Wire_for_ITER_superconducting_magnets_(41809722091).jpg)
- Slide 14 — [Fio supercondutor de V3Ga](https://commons.wikimedia.org/wiki/File:V3GaWire.jpg)
- Slide 15 — [Magneto supercondutor sob campo magnético constante](https://commons.wikimedia.org/wiki/File:Superconducting_magnet._The_effect_of_a_constant_magnetic_field.jpg)
- Slide 16 — [Efeito de vórtices de supercondutor em ferrofluido](https://commons.wikimedia.org/wiki/File:Superconductor_vortex_effect_on_a_ferrofluid.jpg)
- Slide 17 — [Exposição do supercondutor W7-X](https://commons.wikimedia.org/wiki/File:W7-X_exhibit_superconductor.jpg)
- Slide 18 — [Magnetos supercondutores do J-PARC](https://commons.wikimedia.org/wiki/File:Superconducting_Magnets_J-PARC.jpg)
- Slide 19 — [Criostato separador magnético supercondutor](https://commons.wikimedia.org/wiki/File:Superconducting_Magnetic_Separator_Cryostat.jpg)
- Slide 20 — [Corte de magneto supercondutor](https://commons.wikimedia.org/wiki/File:Superconducting_magnet_cutaway.jpg)
- Slide 21 — [Scanner de ressonância magnética](https://commons.wikimedia.org/wiki/File:MRI_Scanner.jpg)
- Slide 22 — [Acelerador científico](https://commons.wikimedia.org/wiki/File:Accélérateur_de_science.jpg)
- Slide 23 — [Projeto SPARC](https://commons.wikimedia.org/wiki/File:Sparc_february_2018.jpg)
- Slide 24 — [Sistemas cristalinos](https://commons.wikimedia.org/wiki/File:Crystal_systems.jpg)

**Licenças e atribuição:** cada arquivo mantém a licença indicada em sua própria página do Commons. Antes de reutilizar isoladamente qualquer imagem fora desta apresentação, confira a licença específica e reproduza a atribuição exigida pelo autor. Arquivos CC BY e CC BY-SA exigem crédito; CC0 e domínio público têm condições diferentes. A apresentação não reivindica autoria das fotografias.

## Observações científicas

- Valores de temperatura crítica são aproximados e podem variar com composição, estequiometria e condições de medida.
- O valor de temperatura de Curie do níquel (335 °C) foi mantido conforme o trecho de Callister disponibilizado, mesmo que outras tabelas possam apresentar valores de referência diferentes.
- A expulsão total de fluxo é válida no regime Meissner; supercondutores do tipo II apresentam penetração de fluxo quantizado no estado misto, entre os campos críticos (H_{c1}) e (H_{c2}).
- A teoria BCS descreve supercondutores convencionais; não se deve assumir que a versão simples do mecanismo elétron–fônon explique integralmente todos os supercondutores não convencionais, como os cupratos.
- Diagramas vetoriais são esquemas didáticos, não desenhos em escala ou reprodução de figuras protegidas dos livros. **Exceção:** a geometria do laço de histerese do slide 10 foi redesenhada no HTML a partir do SVG de Ndthe, [HysteresisSVG.svg](https://commons.wikimedia.org/wiki/File:HysteresisSVG.svg), Wikimedia Commons, licença [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). O original representa histerese ferroelétrica (D–E); nesta apresentação, o traçado foi adaptado para as grandezas magnéticas B–H e recolorido. O desenho é vetorial e está embutido no `index.html`, sem depender do download daquele SVG durante a apresentação. A adaptação mantém a licença CC BY-SA 3.0.
