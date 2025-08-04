# Next.js Todo App



### Prerequisites

Make sure you have Node.js installed on your machine (version 16 or higher).

### Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

### Running the Application

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

### Building for Production

To create a production build:

```bash
npm run build
npm start
```

## Usage

1. **Adding Todos**: Type your task in the input field and click "Add Todo" or press Enter
2. **Completing Todos**: Click the checkbox next to any todo to mark it as completed
3. **Deleting Todos**: Click the "Delete" button to remove a todo permanently
4. **View Statistics**: See your progress with total, completed, and remaining todo counts

## Technology Stack

- **Next.js 14** - React framework with App Router
- **React 18** - UI library
- **TypeScript** - Type safety
- **CSS3** - Custom styling with modern design
- **localStorage** - Client-side data persistence

## Project Structure

```
├── app/
│   ├── globals.css      # Global styles
│   ├── layout.tsx       # Root layout component
│   └── page.tsx         # Main todo app page
├── package.json         # Dependencies and scripts
├── tsconfig.json        # TypeScript configuration
├── next.config.js       # Next.js configuration
└── README.md           # This file
```

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.
