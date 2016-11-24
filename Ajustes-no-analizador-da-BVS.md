
Em 24/11/2016 alterado código da classe **BVSStandardAnalyzer** para passar considerar o hifen como um delimitador na geração das chaves 

Esta alteração visa resolver o seguinte caso, considerando como exemplo o título:

Caries management through the Atraumatic Restorative Treatment (ART) approach and glass-ionomers: update 2013

Para o índice título (ti) que não utiliza o analizador da BVS era gerado as seguintes chaves para o texto **glass-ionomers:**

glass | glassionomers | ionomers

Estas chaves são geradas pois o índice TI utiliza a seguinte configuração de WordDelimiterFilterFactory:
```
<filter class="solr.WordDelimiterFilterFactory" generateWordParts="1" generateNumberParts="1" catenateWords="1" catenateNumbers="1" catenateAll="0" />
```

No caso do BVSStandardAnalyzer era gerado somente a chave 

glass-ionomers

Pois a classe não utilizava o hifen como um delimitador de palavras.

[Link para a linha do código da alteração](https://github.com/bireme/iahx-analyzer/commit/412d51deb579c3407e1137364878282558d5f233#diff-f6ed366c03db5a114190c7fe804d60c6R35)

