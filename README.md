# Graça 🙏
Um aplicativo focado em gerar imagens de bom dia com salmos da Bíblia e que busca trazer inspiração e conteúdo relevante para seus usuários, combinando um design moderno com uma arquitetura robusta e escalável.

Este projeto é um aplicativo mobile cross-platform desenvolvido com Flutter e segue uma arquitetura moderna e escalável. Utiliza MobX para gerenciamento de estado, Dio para comunicação HTTP e integra de forma robusta os serviços Firebase para funcionalidades de backend.

## Tecnologias Chave
O projeto Graça é construído sobre os seguintes pilares tecnológicos:

Categoria	Tecnologia	Uso/Finalidade
Framework	Flutter	Desenvolvimento nativo para Android e iOS a partir de um único código-fonte.
Gerenciamento de Estado	MobX	Reatividade simples e poderosa através de observables, actions e reactions, garantindo uma UI eficiente.
Injeção de Dependência	Get It (com Injectable/Auto)	Facilita a localização de serviços (Service Locator) e a injeção de dependência, isolando a lógica e otimizando a testabilidade.
Requisições HTTP	Dio	Cliente HTTP robusto com suporte a interceptors, FormData e cancelamento de requisições.
Backend as a Service	Firebase	Utilizado para serviços de backend (principalmente Autenticação e Firestore), garantindo funcionalidade em tempo real e escalável.

Exportar para as Planilhas
Estrutura do Projeto
O projeto adota a arquitetura MVVM (Model-View-ViewModel), organizando o código em camadas lógicas para garantir coesão e baixo acoplamento:

lib/
├── core/             # Configurações de Infraestrutura
│   ├── injection/    # Configuração do Get It/Injectable (dependencies.config.dart)
│   ├── network/      # Interceptors e configurações do Dio/Firebase
│   └── errors/       # Modelos de exceções
├── data/             # Camada de Dados (Implementações)
│   ├── datasources/  # Lógica de interação com API (Dio) e Firebase
│   └── repositories/ # Implementação das interfaces de Repositório
├── domain/           # Camada de Domínio (Lógica de Negócios)
│   ├── entities/     # Modelos de dados puros (Entidades)
│   ├── repositories/ # Contratos (Interfaces) dos repositórios
│   └── usecases/     # Lógica de negócios central (regras de negócio)
└── presentation/     # Camada de Apresentação (UI e Estado)
    ├── pages/        # Telas (Widgets)
    ├── stores/       # MobX Stores (Gerenciamento de Estado/ViewModels)
    └── widgets/      # Componentes reutilizáveis
    
Como Começar
Siga estas instruções para configurar e executar o projeto localmente.

Pré-requisitos
Flutter SDK instalado.

Conta e projeto no Firebase Console.

1. Configuração do Firebase
É crucial configurar o Firebase corretamente para que os serviços de autenticação e dados funcionem.

Crie um novo projeto no Firebase Console.

Adicione um aplicativo Android e um iOS ao seu projeto.

Baixe os arquivos de configuração e coloque-os nas pastas corretas:

Android: Adicione o arquivo google-services.json em android/app/.

iOS: Adicione o arquivo GoogleService-Info.plist em ios/Runner/.

2. Configuração do Projeto
Clone o repositório:

Bash

git clone https://github.com/GiovaneLopes/grace

gracecd grace
Instale as dependências:

Bash

flutter pub get
3. Gerando Código (Build Runner)
O projeto utiliza o build_runner para gerar código necessário para o MobX (*.g.dart) e para a injeção de dependência via Injectable (*.config.dart).

Execute o comando a seguir:

Bash

flutter pub run build_runner build --delete-conflicting-outputs
4. Executando o Aplicativo
Com o código gerado, você pode rodar o aplicativo:

Bash

flutter run
Para criar a versão final (Release) para distribuição:

Bash

flutter build apk --release # para Android
flutter build ipa --release # para iOS
