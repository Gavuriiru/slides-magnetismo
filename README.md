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

A apresentação usa reveal.js e fontes hospedadas em CDN/Google Fonts, além de imagens externas. Portanto, é necessária conexão com a internet para carregar todos os recursos. Os diagramas de BCS, momentos eletrônicos, Meissner, domínios e histerese são SVGs autorais embutidos no HTML.

## Publicar com GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch **main** e a pasta **/(root)**.
4. Salve. O GitHub Pages publicará o arquivo `index.html` na URL exibida na própria página de configurações.

## Organização

```
.
├── index.html   # Slides reveal.js + diagramas SVG + notas do apresentador
└── README.md    # Instruções, fontes e créditos
```

## Base bibliográfica

O conteúdo conceitual foi estruturado prioritariamente a partir dos três PDFs enviados para a apresentação:

- **Callister; Rethwisch** — excerto das seções 20.6 e 20.7, páginas impressas 751–754: influência da temperatura, temperaturas de Curie e Néel, domínios e histerese.
- **Cullity; Graham** — *Introduction to Magnetic Materials*, 2ª ed., IEEE Press, 2009. O PDF enviado contém os capítulos 3–7 e 13–16: momentos magnéticos eletrônicos, diamagnetismo, paramagnetismo, ferro/antiferromagnetismo, anisotropia, materiais magnéticos macios e duros e propriedades magnéticas dos supercondutores.
- **PDF de Supercondutividade** — capítulos VII–X: interação elétron–rede, fônons, pares de Cooper, teoria BCS e propriedades do estado supercondutor.

As notas de apresentação também estão em cada slide e foram escritas como texto contínuo, pronto para leitura.

## Complementação externa

Fontes consultadas para exemplos de aplicações e explicações complementares:

- [Harvard Natural Sciences — Meissner Effect](https://sciencedemonstrations.fas.harvard.edu/presentations/meissner-effect): demonstração com YBCO e nitrogênio líquido.
- [IEEE Spectrum — The World's Most Powerful MRI Takes Shape](https://spectrum.ieee.org/the-worlds-most-powerful-mri-takes-shape): magneto supercondutor de pesquisa para ressonância magnética.
- [TME Brazil — Supercondutividade: aplicações e perspectivas](https://www.tme.com/br/pt/news/library-articles/page/78582/supercondutividade-aplicacoes-e-perspectivas/): panorama de aplicações e limitações tecnológicas.
- [ZEISS — Imaging Microstructures, Defects, and Magnetic Domains](https://www.zeiss.com/microscopy/us/applications/materials-science/energy-materials/permanent-magnets.html): imagem de microscopia Kerr de domínios magnéticos.

## Créditos das imagens de fundo

As imagens abaixo são carregadas diretamente dos sites de origem; não foram copiadas para este repositório:

- **Demonstração de levitação de supercondutor:** [Michele Gargiulo — The Floating Magnet Explained](https://www.michelegargiulo.com/blog/floating-magnet-levitation). A imagem da demonstração mostra YBCO resfriado com nitrogênio líquido.
- **Rede cristalina cúbica:** [DeA Scuola — Reticoli cristallini](https://s.deascuola.it/minisiti/genesis/reticoli_cristallini/index.html).
- **Magneto supercondutor de ressonância magnética:** [IEEE Spectrum](https://spectrum.ieee.org/the-worlds-most-powerful-mri-takes-shape).
- **Micrografia de domínios magnéticos:** [ZEISS — Magnetic Domains](https://www.zeiss.com/microscopy/us/applications/materials-science/energy-materials/permanent-magnets.html).
- **Núcleos de transformadores com aço elétrico:** [GNEE Electric — Electrical Steel Transformer Cores](https://www.chinasiliconsteel.com/Content/uploads/2023979243/20230525172502022a5c11a2db4ec3accc0ac0a121891a.jpg?size=550x0).

As imagens são usadas como fundos ilustrativos e mantêm seus créditos nos respectivos sites. Para redistribuição comercial ou publicação fora do contexto acadêmico, confirme as licenças junto aos titulares ou substitua-as por imagens com licença compatível.

## Observações científicas

- Valores de temperatura crítica são aproximados e podem variar com composição, estequiometria e condições de medida.
- O valor de temperatura de Curie do níquel (335 °C) foi mantido conforme o trecho de Callister disponibilizado, mesmo que outras tabelas possam apresentar valores de referência diferentes.
- A expulsão total de fluxo é válida no regime Meissner; supercondutores do tipo II apresentam penetração de fluxo quantizado no estado misto, entre os campos críticos (H_{c1}) e (H_{c2}).
- A teoria BCS descreve supercondutores convencionais; não se deve assumir que a versão simples do mecanismo elétron–fônon explique integralmente todos os supercondutores não convencionais, como os cupratos.
- Diagramas vetoriais são esquemas didáticos autorais, não desenhos em escala ou reprodução de figuras protegidas dos livros.
