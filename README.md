# Websummit-Speakers

🎤 Listagem Dinâmica de Oradores

Projeto desenvolvido em HTML, CSS e JavaScript, com o objetivo de criar uma listagem dinâmica de oradores, permitindo pesquisar, filtrar e apresentar informações em tempo real.

O projeto foi desenvolvido no âmbito de um exercício prático sobre Arrays, métodos de JavaScript e manipulação dinâmica do DOM.

📌 Funcionalidades
Apresentação dinâmica de oradores através de cartões.
Pesquisa de oradores pelo nome.
Pesquisa por empresa.
Pesquisa sem distinguir maiúsculas de minúsculas.
Pesquisa sem distinguir acentos.
Filtro por área temática.
Combinação da pesquisa com os filtros.
Contagem automática dos resultados encontrados.
Mensagem informativa quando não existem resultados.
Botão para limpar os filtros.
Geração automática das opções das áreas temáticas, sem duplicados.
Prevenção da duplicação de cartões na atualização da listagem.
🛠️ Tecnologias utilizadas
HTML5 – Estrutura da página.
CSS3 – Estilização e apresentação dos cartões.
JavaScript – Lógica, pesquisa, filtros e manipulação do DOM.
📚 Conceitos de JavaScript aplicados
Método / Propriedade	Utilização
forEach()	Percorrer e apresentar os nomes dos oradores.
map()	Criar arrays de empresas e áreas temáticas.
filter()	Filtrar oradores por área e pesquisa.
Set	Eliminar áreas temáticas repetidas.
createElement()	Criar elementos HTML dinamicamente.
textContent	Inserir texto nos elementos.
append()	Adicionar elementos ao documento.
classList.add()	Adicionar classes CSS.
addEventListener()	Detetar alterações e interações do utilizador.
normalize()	Normalizar texto e ignorar acentos.
👥 Dados de exemplo

O projeto utiliza seis oradores fictícios, distribuídos por três áreas temáticas:

Inteligência Artificial
Marketing Digital
Cibersegurança

Cada orador possui três informações:

Nome
Empresa
Área temática
🚀 Como executar o projeto
Clonar o repositório:
bash
git clone https://github.com/TEU-UTILIZADOR/TEU-REPOSITORIO.git

Entrar na pasta do projeto:
bash
cd TEU-REPOSITORIO

Abrir o ficheiro index.html num navegador.

Não é necessário instalar dependências nem configurar um servidor.

🔎 Exemplos de utilização
Pesquisar Ana Silva para encontrar uma oradora pelo nome.
Pesquisar TechAI para encontrar um orador pela empresa.
Pesquisar inteligencia para testar a pesquisa sem acentos.
Selecionar Cibersegurança para visualizar apenas os oradores dessa área.
Combinar uma pesquisa com um filtro temático.
Utilizar o botão Limpar filtros para repor a listagem completa.
📁 Estrutura do projeto
text
listagem-oradores/
│
├── index.html
└── README.md


O HTML, CSS e JavaScript encontram-se organizados no mesmo ficheiro index.html.

🎯 Objetivos de aprendizagem
Compreender e utilizar métodos de arrays em JavaScript.
Manipular elementos HTML através do DOM.
Gerar conteúdos HTML dinamicamente.
Implementar pesquisa e filtros em tempo real.
Trabalhar com eventos JavaScript.
Utilizar Set para eliminar valores duplicados.
Desenvolver uma interface simples e interativa
