Mason UI
Build interfaces with purpose.

Mason UI is an open-source, modular design system for Flutter, designed to help developers build beautiful, consistent, accessible, and scalable user interfaces.

It provides a unified foundation for design tokens, theming, reusable components, and UI composition — giving developers the flexibility to create distinctive experiences without sacrificing consistency.

One foundation. Infinite possibilities.
✨ Vision

Building great interfaces should not mean reinventing the same foundations in every project.

Mason UI aims to provide a thoughtfully engineered design system that makes UI development more consistent, predictable, and enjoyable.

Rather than being just another widget library, Mason UI is designed as a modular ecosystem where every layer has a clear responsibility and can evolve independently.

🚀 Features

Design Tokens

Semantic color palettes.
Typography scales.
Spacing and sizing systems.
Border radius and elevation.
Customizable design foundations.

Theming Engine

Light and dark themes.
Custom theme configurations.
Semantic theme extensions.
Dynamic theme switching.
Multi-brand customization.

Component Library

Buttons and interactive elements.
Input fields and form controls.
Cards and containers.
Dialogs and bottom sheets.
Navigation components.
Layout and display components.

Developer Experience

Consistent and intuitive APIs.
Modular package architecture.
Comprehensive documentation.
Interactive component showcase.
Testing utilities.

Accessibility

Semantic widget support.
Keyboard and focus navigation.
Accessible interaction states.
Configurable visual contrast.
🏗️ Architecture

Mason UI follows a modular monorepo architecture, built around independent Dart and Flutter packages.

text
mason-ui/
│
├── packages/
│ ├── mason_ui_core/
│ ├── mason_ui_tokens/
│ ├── mason_ui_theme/
│ └── mason_ui_components/
│
├── apps/
│ └── showcase/
│
├── docs/
│
├── melos.yaml
├── pubspec.yaml
└── README.md

Package Responsibility
mason_ui_core Shared foundations and core abstractions
mason_ui_tokens Design tokens and visual primitives
mason_ui_theme Theme configuration and management
mason_ui_components Reusable Flutter UI components
showcase Interactive component playground

Each package has a dedicated responsibility, allowing independent development, testing, and evolution.

🛠️ Tech Stack
Flutter — Cross-platform UI framework.
Dart — Primary programming language.
Melos — Monorepo management.
Dart Workspaces — Dependency and workspace resolution.
GitHub Actions — Continuous integration and automation.
📦 Getting Started
Prerequisites
Flutter SDK
Dart SDK
Git
Melos
Clone the repository
bash
git clone https://github.com/YOUR_USERNAME/mason-ui.git

cd mason-ui

Install dependencies
bash
dart pub get

Run static analysis
bash
melos run analyze

Run tests
bash
melos run test

Launch the showcase
bash
cd apps/showcase

flutter run

🎨 Example

The intended API is designed to be simple and expressive.

dart
MaterialApp(
theme: MasonTheme.light(),
darkTheme: MasonTheme.dark(),
themeMode: ThemeMode.system,
home: Scaffold(
body: Center(
child: MasonButton(
variant: MasonButtonVariant.primary,
onPressed: () {},
child: const Text('Get started'),
),
),
),
);

API example illustrating the intended developer experience. Components and APIs are subject to change during development.

🧭 Roadmap
Initial repository setup
Monorepo architecture foundation
Core package implementation
Design tokens system
Theme engine
Initial component library
Interactive showcase
Accessibility improvements
Golden and widget testing infrastructure
Documentation website
First stable release on pub.dev
🤝 Contributing

Contributions, suggestions, and discussions are welcome.

Whether it's reporting a bug, proposing a new component, improving documentation, or discussing architectural decisions, every contribution helps Mason UI grow.

Contribution guidelines will be published as the project matures.

📄 License

Mason UI is intended to be released under the MIT License.

See the LICENSE file for details.

<p align="center">

Mason UI

Build interfaces with purpose.

Made with ❤️ and Flutter.

</p>
