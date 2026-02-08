# Tanghulu Master Wiki & tools

A comprehensive fan-made resource for Tanghulu Master players, featuring recipe databases, code tracking, and gameplay tools.

## Overview

This project is a static website built with Hugo that serves as a community resource for Tanghulu Master players. It includes:

- Recipe database with 37+ recipes (Parfait Café, K-Lunch, and Secret recipes)
- Daily updated code tracking system
- Material reference guide
- Interactive tools for profit calculation and item analysis
- Beginner-friendly game guides

The website is deployed at [tanghulumaster.com](https://tanghulumaster.com).

## Features

### Recipe Database
Complete collection of in-game recipes including:
- Parfait Café recipes with ingredient breakdowns
- K-Lunch menu items with profit calculations
- Christmas roast recipes with cooking stages
- Secret recipe combinations

Each recipe entry includes:
- Required ingredients and their quantities
- Profit margins and pricing
- Rarity classification
- Visual references

### Code Tracking
Automated system for tracking game codes:
- Daily code updates
- Categorization by reward type (outfits, tables, items)
- Expiration tracking
- Historical code archive

### Interactive Tools
Web-based calculators and utilities:
- Profit calculator for recipe optimization
- Item recommendation engine
- Cost-benefit analysis tools
- Sales planning dashboard

### Game Guides
Comprehensive documentation covering:
- Beginner tutorials
- Advanced strategies
- Troubleshooting guides
- Platform-specific instructions (PC, mobile)

## Technology Stack

- **Hugo** - Static site generator for fast, secure hosting
- **Tailwind CSS** - Utility-first CSS framework
- **YAML** - Structured data storage for recipes, codes, and materials
- **JavaScript** - Client-side interactivity for tools and calculators
- **Google Analytics 4** - Usage analytics
- **Microsoft Clarity** - User behavior insights

## Project Structure

```
tanghulu-master-wiki/
├── content/           # Markdown content pages
│   ├── codes/        # Code redemption pages
│   ├── recipes/      # Recipe listings
│   ├── materials/     # Material reference
│   ├── guides/       # Tutorial content
│   └── tools/       # Interactive tool pages
├── layouts/         # Hugo templates
├── static/          # Static assets (images, CSS, JS)
└── hugo.toml       # Site configuration
```

## Getting Started

### Prerequisites
- Hugo 0.154.5 or higher
- Node.js (for Tailwind CSS)
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/tanghulu-master-wiki.git
cd tanghulu-master-wiki
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
hugo server -D
```

4. Build for production:
```bash
hugo
```

## Data Management

### Updating Codes
Codes are stored in `data/codes.yaml` with the following structure:

```yaml
codes:
  outfits:
    - code: "EXAMPLE"
      reward: "Example Outfit"
      rarity: "common"
      is_new: true
```

### Adding Recipes
Recipes follow this format in `data/recipes.yaml`:

```yaml
recipes:
  - id: recipe-id
    name: "Recipe Name"
    category: "parfait"
    module: "parfait-cafe"
    images:
      default: "path/to/image.png"
    components:
      - type: "base"
        items: ["Ingredient 1", "Ingredient 2"]
    pricing:
      profit: 1000
    rarity: "common"
    icon: "🍓"
```

## Contributing

We welcome contributions from the community! Areas where you can help:

### Content Updates
- Add new recipes as they're released in-game
- Update code information
- Improve guide accuracy
- Translate content to other languages

### Technical Improvements
- Enhance tool functionality
- Improve website performance
- Fix bugs or issues
- Add new features

### Documentation
- Improve code comments
- Update this README
- Create contribution guides

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please ensure your code follows the existing style and includes appropriate tests.

## Roadmap

### Planned Features
- [ ] User account system for saving preferences
- [ ] Recipe rating and review system
- [ ] Mobile app version
- [ ] Multi-language support (Korean, Japanese)
- [ ] Real-time code notifications
- [ ] Community forum integration

### Under Development
- [ ] Advanced profit optimization algorithm
- [ ] Recipe recommendation engine
- [ ] Player leaderboard system

## Performance

The website is optimized for:
- **Fast Loading**: Static site generation with Hugo
- **Mobile Responsiveness**: Tailwind CSS for responsive design
- **SEO**: Proper meta tags, sitemaps, and structured data
- **Accessibility**: WCAG 2.1 AA compliance
- **Browser Support**: Chrome, Firefox, Safari, Edge (latest 2 versions)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Tanghulu Master game developers for creating an engaging game
- The Hugo community for excellent documentation and support
- Contributors who help maintain and improve this resource
- Players who share codes, tips, and strategies

## Contact

- **Website**: [tanghulumaster.com](https://tanghulumaster.com)
- **Issues**: [GitHub Issues](https://github.com/yourusername/tanghulu-master-wiki/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/tanghulu-master-wiki/discussions)
