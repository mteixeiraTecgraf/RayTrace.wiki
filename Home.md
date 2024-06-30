# RayTrace

Este software é uma implementação de um algoritmo de traçado de raios em um framework web, com modelagem de cena e configuração de parâmetros. O programa se enquadra na área de computação gráfica e destina-se a pessoas interessadas em entender a modelagem de um simulador físico de cenas gráficas utilizando algoritmos de traçado de raios com iluminação global e técnicas de aceleração do processo. Embora utilize uma tecnologia que pode se tornar obsoleta rapidamente, espera-se que seja uma ferramenta valiosa para a experimentação de algoritmos e aprendizado de técnicas.


![image](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/12bf5613-eb3b-45eb-aec5-706c3d6a0635)

## Funções Específicas
- Exibição de um modelo de renderizador.
- Framework para modelagem de cenas.
- Visualização de cenas modeladas para renderização com RayTrace.
- Monitoramento de parâmetros de performance da renderização.
- Visualização de profundidades de raios para compreensão dos algoritmos.
- Customização de configurações, incluindo:
  - Teste de colisão (Hit Test)
  - Renderização de normais no ponto de colisão (Hit point Normal Render)
  - Ângulo de incidência do raio (Hit Incidence Angle)
  - Decaimento beta (Beta decay)
- Implementação utilizando técnicas de estimação de integrais de Monte Carlo.
- Utilização da técnica da roleta russa.

## Público-alvo
O programa foi concebido para atender alunos de computação gráfica, algoritmos de traçado de raios, técnicas de simulação física e técnicas de otimização.

## Natureza do Programa
Este é um experimento web de modelagem e aplicação de algoritmos de traçado de raios com diversas configurações e cenários.

## Ressalvas
O software utiliza processamento em CPU, podendo ser mais lento que aplicações convencionais que utilizam GPU e/ou aceleradores gráficos.


## Visão de Projeto

***

### Cenário 1: Adição de Nova Entidade

João, um estudante de computação gráfica, está desenvolvendo um projeto de modelagem 3D para seu curso e quer adicionar uma nova entidade à sua cena, composta por formas geométricas e materiais personalizados. Ele abre o software e usa a interface de modelagem para criar uma nova entidade. João escolhe um cubo como forma base e aplica um material metálico com textura personalizada. Após configurar as propriedades da entidade, João clica em "Carregar". A nova entidade é renderizada perfeitamente na cena, com as propriedades definidas por João, mostrando que o sistema é flexível e suporta a adição de novas entidades sem problemas.

### Cenário 2: Customização Avançada de Iluminação

Maria, uma designer de iluminação cênica, está utilizando o software para simular diferentes configurações de iluminação para um palco teatral. Maria ajusta os parâmetros de iluminação na interface do software, alterando a intensidade, cor e posição das fontes de luz. Ela adiciona uma luz direcional para simular o foco do holofote principal e uma luz ambiente para criar um efeito de preenchimento suave. A cena é renderizada com sombras realistas e reflexos precisos, permitindo que Maria visualize como as diferentes configurações de iluminação afetarão o ambiente cênico, demonstrando a eficiência e precisão do algoritmo de traçado de raios implementado.


### Cenário Negativo 1 - Falha na Importação de Formato Externo

João tenta importar um arquivo de cena em um formato pouco comum, que não é suportado pelo sistema. João seleciona o arquivo no formato XYZ e clica em "Importar". Ele espera que o modelo apareça na tela para começar a avaliá-lo. O sistema exibe uma mensagem de erro informando que o formato do arquivo não é suportado. João não consegue importar o modelo, evidenciando a necessidade de suportar mais formatos ou fornecer melhores mensagens de erro e instruções.


### Cenário Negativo 2 - Erro de Renderização devido a Sobrecarga de Recursos

João cria cenas complexas com muitos detalhes, está trabalhando em uma cena detalhada com muitos objetos, texturas de alta resolução e efeitos de iluminação complexos, usando um laptop com recursos limitados. João adiciona diversos objetos e configura múltiplas fontes de luz e efeitos de sombra. Ele inicia a renderização esperando ver o resultado final em alta qualidade. O sistema começa a processar a cena, mas devido à sobrecarga de CPU e alto consumo de memória, torna-se extremamente lento e eventualmente trava. João percebe que a renderização de cenas muito complexas em hardware limitado é inviável, destacando a necessidade de otimizações ou avisos sobre limitações de recursos.

## Documentação Técnica do Projeto

Esta seção da Wiki se destina a pessoas que queiram reutilizar, total ou parcialmente, o seu programa. Portanto, ofereça todas as informações necessárias. Os três itens a seguir são os mais utilizados. Escolha com o(a) orientador(a) do projeto quais destes itens devem ser incluídos. Para cada item incluído, crie uma seção específica.
- [ ] TODO Descrição ou modelo de arquitetura, dados, semântica ou outra dimensão relevante do software 
- [ ] TODO Descrição ou modelo funcional do software
- [ ] TODO Sobre o código (detalhes da linguagem ou da técnica de programação utilizada, da estratégia de comentários em linha, das diretivas de compilação, se houver, etc.)


## Arquitetura

A arquitetura do software segue um modelo baseado em componentes, utilizando o framework Angular para a interface web. A aplicação está dividida em camadas distintas para facilitar a manutenção, a escalabilidade e a clareza do código.

### Camadas da Arquitetura

1. **Interface do Usuário (UI):**
   - Desenvolvida com Angular.
   - Responsável por fornecer uma interface interativa para os usuários modelarem cenas e ajustarem configurações de renderização.
   - Componentes principais incluem formulários de entrada, visualização de cena, e controles de configuração.

2. **Modelo da aplicação:**
   - Implementada em TypeScript.
   - Contém a lógica para manipulação de entidades, materiais, formas e transformações.
   - Gerencia a interação entre a interface do usuário e a camada de renderização.

3. **Renderização:**
   - Algoritmo de traçado de raios personalizado.
   - Processamento realizado na CPU, utilizando técnicas de estimação de integrais de Monte Carlo e roleta russa.
   - Suporta configurações personalizadas de iluminação e materiais.

4. **Carregamento de Dados:**
   - Configurações e cenas são definidas por arquivos YAML.
   - Não há armazenamento persistente das cenas no servidor; tudo é processado e gerado no lado do cliente.


## Dados

![classDiagram](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/618469ba-6885-41dd-8cfb-63105d5fe901)

Os dados principais manipulados pelo software incluem definições de cenas, entidades, materiais e transformações. Esses dados são fornecidos pelo usuário em um formato YAML e transformados em estruturas internas para renderização.

### Estrutura de Dados

1. **Configurações:**
   - Parâmetros de renderização, como resolução, qualidade, e técnicas de otimização.

2. **Cenas:**
   - Conjunto de entidades que compõem a cena a ser renderizada.
   - Cada entidade possui definições para nome, material, forma e transformações.

3. **Entidades:**
   - **Name:** Identificador único da entidade.
   - **Material:** Tipo de material e seus parâmetros (por exemplo, cor, refletividade).
   - **Shape:** Tipo de forma (esfera, cubo, etc.) e seus parâmetros.
   - **Transforms:** Sequência de transformações aplicadas à entidade (escala, translação, rotação, matriz).

Abaixo, podemos ver um modelo simplificado do arquivo YAML para montar a cena.


- [ ] TODO Escrever sobre o Modelo de Exemplo
```yaml
CONFIG:
  scene_name: "Example Scene"
  background_color: "#000000"
  render_quality: "high"

SCENE:
  CAMERA:
    ACTIONS:
    - ROTATE_X: -10
    - ADD_ORIGIN: 
        ...
  entities:
    - NAME: "Pontual Light 1"
      LIGHT:
        TYPE: "Pontual"
        ...
    - NAME: "Floor"
      MATERIAL:
        TYPE: "Phong"
        ...
      SHAPE:
        TYPE: "Box"
      TRANSFORMS:
        - TRANSLATE:
           ...
        - SCALE:
           ...
    - NAME: "Sphere"
      MATERIAL:
        TYPE: "Phong"
           ...
      SHAPE:
        TYPE: "Sphere"
      TRANSFORMS:
        - TRANSLATE:
           ...

```

## Semântica

A semântica do software refere-se ao significado e uso dos dados de configuração e modelagem das cenas. Cada parâmetro definido no arquivo YAML tem um propósito específico e contribui para a construção da cena final renderizada.

### Semântica dos Principais Componentes

1. **Configurações:**
   - Definem como a renderização será executada, incluindo aspectos de performance e qualidade.

2. **Entidades e Materiais:**
   - Definem os objetos na cena e como eles interagem com a luz. Materiais específicos determinam propriedades visuais como cor, transparência e reflexão.

3. **Formas e Transformações:**
   - Definem a geometria dos objetos e como eles são posicionados e orientados na cena.

4. **Interação Raio na Cena**
<img width="683" alt="ModeloInteração raio-cena" src="https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/a01c125d-ee91-4566-8312-71081cba2cd5">


## Fluxo de Trabalho

O fluxo de trabalho típico para o uso do software é o seguinte:

1. **Criação da Cena:**
   - O usuário escreve um arquivo YAML definindo a cena, incluindo entidades, materiais, formas e transformações.

2. **Importação da Configuração:**
   - A aplicação lê o arquivo YAML e transforma os dados em estruturas internas.

3. **Configuração da Renderização:**
   - O usuário ajusta parâmetros de renderização na interface do usuário.

4. **Processamento da Cena:**
   - A lógica de aplicação interpreta as configurações e prepara a cena para renderização.

5. **Renderização:**
   - O algoritmo de traçado de raios é executado, processando a cena e gerando a imagem final.

6. **Exibição:**
   - A imagem renderizada é exibida na interface do usuário.

Abaixo podemos ver um diagrama de sequencia ilustrando o Fluxo mostrado anteriormente

![SequenceDiagramA](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/4f5291af-9f34-4391-9b49-71e674299175)


## Requisitos Funcionais

### 1. Exibição do Modelo de Renderizador
- **ID:** RF-01
- **Descrição:** O sistema deve ser capaz de renderizar cenas gráficas configuradas pelo usuário.
- **Entrada:** Arquivo de configuração YAML contendo a definição da cena.
- **Saída:** Renderização visual da cena definida.

### 2. Modelagem de Cenas
- **ID:** RF-02
- **Descrição:** O sistema deve fornecer modelos que permitam aos usuários modelar cenas gráficas.
- **Entrada:** Interface de usuário para definição de entidades, materiais, formas e transformações.
- **Saída:** Cena modelada pronta para renderização.

### 3. Visualização de Cenas Modeladas para Renderização com RayTrace
- **ID:** RF-03
- **Descrição:** O sistema deve permitir a visualização de cenas modeladas utilizando o algoritmo de traçado de raios.
- **Entrada:** Cena modelada.
- **Saída:** Visualização da cena renderizada.

### 4. Monitoramento de Parâmetros de Performance da Renderização
- **ID:** RF-04
- **Descrição:** O sistema deve monitorar e exibir parâmetros de performance durante a renderização.
- **Entrada:** Processos de renderização.
- **Saída:** Métricas de performance (tempo de renderização, uso de CPU, etc.).

### 5. Visualização de Profundidades de Raios para Compreensão dos Algoritmos
- **ID:** RF-05
- **Descrição:** O sistema deve permitir a visualização das profundidades dos raios para ajudar na compreensão dos algoritmos de traçado de raios.
- **Entrada:** Processos de renderização com traçado de raios.
- **Saída:** Visualização das profundidades dos raios.

### 6. Customização e Técnicas de Renderização
- **ID:** RF-06
- **Descrição:** O sistema deve permitir a customização de várias configurações e ativação do uso de técnicas avançadas de renderização para experimentação de algoritmos.
- **Sub-requisitos:**
  - **Configurações de Renderização:**
    - **Teste de Colisão (Hit Test):** Verificação dos pontos de colisão dos raios.
    - **Renderização de Normais no Ponto de Colisão (Hit Point Normal Render):** Visualização das normais no ponto de colisão.
    - **Ângulo de Incidência do Raio (Hit Incidence Angle):** Cálculo do ângulo de incidência dos raios.
    - **Decaimento Beta (Beta Decay):** Aplicação da técnica de decaimento beta.
  - **Técnicas:**
    - **Estimação de Integrais de Monte Carlo:** Implementação para a renderização utilizando estimação de Monte Carlo.
    - **Roleta Russa:** Implementação para otimização do traçado de raios.

## Requisitos Não Funcionais

### 1. Desempenho
#### 1.1. Monitoramento do Tempo de Renderização
- **ID:** RNF-01
- **Descrição:** O sistema deve permitir que os usuários acompanhem e estimem a duração da renderização de cenas.
- **Prioridade:** Alta

#### 1.2. Especificações de Hardware
- **ID:** RNF-02
- **Descrição:** O sistema deve utilizar CPU e consumir até 4GB de RAM, sendo projetado para configurações de hardware modernas.
- **Prioridade:** Alta

### 2. Usabilidade
#### 2.1. Interface do Usuário
- **ID:** RNF-03
- **Descrição:** A interface do sistema deve ser uma aplicação web desenvolvida com o framework Angular.
- **Prioridade:** Alta

#### 2.2. Suporte a Múltiplos Idiomas
- **ID:** RNF-04
- **Descrição:** A interface do sistema deve oferecer suporte para termos em inglês e português.
- **Prioridade:** Média

### 3. Confiabilidade
#### 3.1. Tratamento de Falhas de Hardware
- **ID:** RNF-05
- **Descrição:** O sistema não deve tratar falhas de hardware durante a renderização, mas deve ser robusto para falhas comuns.
- **Prioridade:** Média

### 4. Manutenibilidade
#### 4.1. Convenções de Codificação
- **ID:** RNF-06
- **Descrição:** O sistema deve ser desenvolvido utilizando orientação a objetos e TypeScript, seguindo boas práticas de codificação.
- **Prioridade:** Alta

### 5. Portabilidade
#### 5.1. Sistemas Operacionais Suportados
- **ID:** RNF-07
- **Descrição:** O sistema deve ser compatível com qualquer sistema operacional capaz de executar um servidor web e cliente HTML5.
- **Prioridade:** Alta

#### 5.2. Navegadores Suportados
- **ID:** RNF-08
- **Descrição:** O sistema deve ser compatível com qualquer navegador moderno que suporte aplicações web desenvolvidas em Angular.
- **Prioridade:** Alta

### 6. Tecnologia e Implementação
#### 6.1. Uso de Modelos e Classes Próprias
- **ID:** RNF-09
- **Descrição:** O sistema deve utilizar modelos e classes próprias para a modelagem e renderização de cenas, sem recorrer a ferramentas prontas ou bibliotecas externas específicas para essa tarefa.
- **Prioridade:** Alta

#### 6.2. Exclusão de Aceleradores Gráficos
- **ID:** RNF-10
- **Descrição:** O sistema não deve utilizar aceleradores gráficos como GPUs para o processamento de renderização.
- **Prioridade:** Alta

#### 6.3. Implementação de Algoritmos Internamente
- **ID:** RNF-11
- **Descrição:** Todos os algoritmos de renderização e traçado de raios devem ser implementados internamente, sem utilizar algoritmos prontos ou bibliotecas externas.
- **Prioridade:** Alta

## Manual de Utilização para Usuários Contemplados

- [ ] TODO Escrever sobre o Manual de Utilização
> O manual de utilização deve ser elaborado **para todos os tipos de usuários contemplados**. Deve também ser consistente com todo o restante do conteúdo da Wiki, o que inclui descrição, cenários e documentação técnica.

O formato mais prático para a elaboração de um manual de uso é seguir a estrutura sugerida a seguir, **para cada tarefa que o usuário pode realizar (o que envolve usar várias funções) e para cada função básica que o programa oferece**:

```
{ 
  Guia de Instruções:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para [Tarefa A: por exemplo, no cenário usado, BUSCAR VÍDEO] faça:
  Passo 1: ...
  Passo 2: ...
  ...
  Passo N: ...

  >>> Se houver diferentes maneiras de realizar a Tarefa A, descreva cada uma delas.
  >>> E se em certos contextos, uma alternativa for melhor que outra, informe e explique.

  Exceções ou potenciais problemas:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Se [Condição Prevista C1: por exemplo, o vídeo for encontrado mas o link está 'quebrado']
     {
     Então faça: [Passo 1, Passo 2, ..., Passo N] 
     ou
     É porque: [explique o problema, se não há uma sugestão para solucionar] 
     } 
  
  Se [Condição Prevista C2: ... 
  ...
  Se [Condição Prevista CN: ...      
}

>>> Repita a estrutura do Guia acima para cada tarefa e função básica.

```
## Cenas
![Cena3_config1_01](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/415e10b3-2542-4e1c-bf9c-a4ef7c01ffee)

![image](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/755aec31-4f2e-4808-9c2a-12c7caffec4a)
![Cena2_config5_25](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/83cb2303-cb36-442a-b614-8723d4405789)

![image](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/eab3e4e9-a52a-4690-bf2a-4d07ffbc8bc1)

![scene4_config1_15](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/baca317a-71a2-46dd-9021-e50c5a3d65bf)
![Scene4_config2_200](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/a8aeda70-69a3-42b0-a5a2-4402dc04dfbc)
![normal1](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/b49d1005-0f0c-408a-91d1-cd8e77b43927)
![normal2](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/30986097-6581-4829-b1ee-23490553016b)


### Outras
![Canvas_0_100x100_116_Normal](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/409ae54e-fe8f-4a17-b48d-a082f0199b1e)
![Canvas_0_100x100_120](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/7f4c5462-a188-459c-ae4f-9054440a970b)
![Canvas_1_100x100_120](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/554e5b68-1d32-4592-bae2-74185e78e4bb)
![Canvas_2_100x100_120](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/c4644c38-1689-4ee8-922c-29b72578f18e)
![Canvas_3_100x100_120](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/fc5793f3-b2ec-4173-aa28-cc6ee0b4c35b)
![Canvas_4_100x100_120](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/8592ede6-73e4-4f5c-938e-d98f60dc3284)
![Canvas_5_100x100_120](https://github.com/mteixeiraTecgraf/RayTrace/assets/104939740/1143a9ee-c3df-4388-a258-9955de891d96)

## Observação
- Este Projeto foi inicialmente desenvolvido como parte da disciplina de Fundamentos a Computação Gráfica do Curso de Mestrado em Ciencia da Computação da PUC-RIO
- Esta documentação foi atualizada como parte da disciplina de Projeto Final de Programação do Curso de Mestrado em Ciencia da Computação da PUC-RIO
- O modelo de referencia para este trabalho pode ser encontrado [neste Link](https://www.pbr-book.org/). Acesse para mais informações.