# Cart Application

This is the Cart application, part of the NxExample monorepo. Built with React and Nx, this application provides shopping cart functionality.

## 🏈 Superbowl Announcement

**Don't miss the big game!**

Join us for the Superbowl - the biggest sporting event of the year!

- **Date**: Sunday, February 12, 2024
- **Time**: 6:30 PM ET
- **Where to Watch**: Check your local listings for broadcast information
- **Stream Online**: Available on major streaming platforms

Get your snacks ready, invite your friends, and enjoy the game! Visit [superbowl.com](https://www.superbowl.com) for more information, highlights, and exclusive content.

---

## About

The Cart application is a React-based shopping cart interface that allows users to:
- View products in their cart
- Update quantities
- Remove items
- Proceed to checkout

## Development

### Serve the application

```bash
nx serve cart
```

The application will be available at `http://localhost:4201/`.

### Build the application

```bash
nx build cart
```

Build artifacts will be stored in the `dist/apps/cart` directory.

### Running tests

```bash
nx test cart
```

### Deploy

```bash
nx deploy cart
```

## Project Structure

- `src/app/` - Application components and logic
- `src/assets/` - Static assets
- `src/environments/` - Environment configuration files

## Technologies

- **Framework**: React
- **Build Tool**: Nx with Webpack
- **Testing**: Jest
- **Language**: TypeScript

## Related

This application is part of the Nx Examples monorepo. See the [root README](../../README.md) for more information about the workspace.
