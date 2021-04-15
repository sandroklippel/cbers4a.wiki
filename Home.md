# Composição colorida e fusão com a banda PAN

Passo a passo de como fazer uma composição colorida e uma fusão das bandas multiespectrais com a banda pancromatica do sensor WPM do CBERS4A.

1. Na caixa de ferramentas selecione dentro da pasta CBERS4A a ferramenta "RGBN Composite".

![cx ferramentas](img/cx_ferramentas.png)

2. Na tela da ferramenta adicione as 4 camadas. BAND3 = red, BAND2 = green, BAND1 = blue e BANDA4 = NIR. Deixe a BAND0 (pancromatica) de fora nesse momento. Em "VRT file" selecione um diretorio e nome de arquivo, não precisa extensão. É para ser um arquivo .vrt. Selecione EXECUTAR.

![cx ferramentas](img/rgbn_composite.png)

3. Selecione a área de interesse em fazer a fusão com a pancromatica de 2m.

![cx ferramentas](img/selecionar_roi.png)

4. Usar a ferramenta "Pansharpening" dentro da pasta CBERS4A.

![cx ferramentas](img/pansharpening.png)

5. Em "Panchromatic layer" selecionar a "...BAND0". Em "Multispectral layer" selecionar a composição colorida criada nas etapas anteriores (arquivo VRT). Red/Green/Blue Band serão preenchidas automaticamente, mas a "NIR Band" tem que ser selecionada (nir).
6. Em "Output extent" selecione "Usar extensão da tela do mapa". Pode-se aproveitar e reprojetar para um SRC local (EPSG:31982 por exemplo) selecionando o mesmo em "Output CRS".
7. Em "Output layer" não deve ser preenchido, deixar o padrão que é "[Salvar em arquivo temporário]". Agora é só clicar em EXECUTAR.

![cx ferramentas](img/resultado_pansharpening.png)

8. Pode demorar algum tempo se a área for muito grande. Após finalizado a camada é adicionada na tela. Pode fechar a janela.
9. Resultado, imagem colorida com 2 metros de resolução.

![cx ferramentas](img/composicao_rgb.png)

10. Pode-se trocar para uma composição falsa-cor, colocando a banda "nir" no lugar da "green" e a "green" no lugar da "blue" na simbologia do Raster.

![cx ferramentas](img/composicao_nir.png)




