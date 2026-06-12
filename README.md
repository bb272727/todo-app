# Todo List App 📝

A beautiful, fully functional todo list application with local storage built with React Native & Expo.

## Features

✅ **Add Tasks** - Create todos with title, description, category, and priority  
✅ **Edit Tasks** - Update task details anytime  
✅ **Delete Tasks** - Remove tasks you no longer need  
✅ **Mark Complete** - Check off completed tasks  
✅ **Categories** - Organize tasks by Work, Personal, Shopping, Health, Other  
✅ **Priority Levels** - Set High, Medium, or Low priority  
✅ **Due Dates** - Add custom due date information  
✅ **Local Storage** - Data persists across app sessions  
✅ **Statistics** - View completion rate and task breakdown  
✅ **Filters** - View All, Active, or Completed tasks  
✅ **Search & Sort** - Find tasks easily  

## Tech Stack

- **React Native** - Cross-platform mobile framework
- **Expo** - Development platform
- **TypeScript** - Type-safe code
- **React Navigation** - Tab and stack navigation
- **AsyncStorage** - Local persistent storage
- **React Native Vector Icons** - Beautiful icons

## Project Structure

```
todo-app/
├── App.tsx                      # Main app with navigation
├── src/
│   ├── screens/
│   │   ├── HomeScreen.tsx       # Task list view
│   │   ├── AddTodoScreen.tsx    # Create new task
│   │   ├── TodoDetailScreen.tsx # View & edit task
│   │   └── StatsScreen.tsx      # Statistics & analytics
│   └── services/
│       └── TodoStorage.ts       # Local storage logic
├── package.json
├── app.json                     # Expo config
└── tsconfig.json               # TypeScript config
```

## Getting Started

### Prerequisites

- Node.js (v16+)
- npm or yarn
- Expo CLI: `npm install -g expo-cli`

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/bb272727/todo-app.git
cd todo-app
```

2. **Install dependencies**
```bash
npm install
```

3. **Start the app**
```bash
npm start
```

### Run on Devices

**iOS:**
```bash
npm run ios
```

**Android:**
```bash
npm run android
```

**Web:**
```bash
npm run web
```

## How to Use

### Create a Task
1. Tap the **+** button on the home screen
2. Enter task title and optional description
3. Select a category (Work, Personal, Shopping, Health, Other)
4. Set priority level (Low, Medium, High)
5. Add a due date
6. Tap "Add Task"

### View Tasks
- See all tasks on the home screen
- Filter by **All**, **Active**, or **Completed**
- Tasks show category badge and priority level

### Edit a Task
1. Tap on any task to view details
2. Tap the edit icon
3. Modify any fields
4. Tap check to save

### Complete a Task
- Tap the checkbox next to any task
- Task will move to completed section

### Statistics
- View total, completed, and active task counts
- See completion rate percentage
- View breakdown by category and priority
- Clear completed or all tasks

## Local Storage

The app uses **AsyncStorage** to save all tasks locally. This means:
- ✅ Data persists when you close the app
- ✅ Offline functionality
- ✅ No server needed for MVP
- ✅ Quick response times

## Data Structure

Each todo is stored as:
```typescript
{
  id: string;              // Unique identifier
  title: string;           // Task title
  description: string;     // Detailed description
  category: string;        // work, personal, shopping, health, other
  completed: boolean;      // Task completion status
  dueDate: string;         // Custom due date
  priority: string;        // low, medium, high
  createdAt: string;       // Creation timestamp
}
```

## Features in Detail

### Categories
- **Work** - Professional tasks and deadlines
- **Personal** - Personal goals and reminders
- **Shopping** - Shopping list items
- **Health** - Health and fitness goals
- **Other** - Miscellaneous tasks

### Priority Levels
- 🔴 **High** - Urgent tasks
- 🟡 **Medium** - Regular tasks
- 🟢 **Low** - Can wait tasks

### Statistics
- Total tasks count
- Completed vs Active tasks
- Completion percentage
- Breakdown by category
- Breakdown by priority

## Future Enhancements

- 🔔 Push notifications for due dates
- 📱 Cross-device sync
- 🎨 Dark mode
- 🏷️ Tags and labels
- ⏰ Time-based reminders
- 📤 Export/Import tasks
- 🔐 Password protection
- 🌍 Cloud backup
- 📊 Advanced analytics
- 🎯 Recurring tasks

## Contributing

Feel free to fork and submit pull requests!

## License

MIT License - Feel free to use and modify

## Contact

Questions or suggestions? Feel free to reach out!

---

**Made with ❤️ for productivity lovers** 📝✨
Never miss a task again!
