 <img width="20" height="20" alt="image-removebg-preview (4)" src="https://github.com/user-attachments/assets/64d40805-f4e4-4ef2-aafa-f091476ab175" />
 FitCoach AI

FitCoach AI is a modern fitness assistant designed to deliver personalized workouts, diet recommendations, and progress insights. The app features a dark, fitness-themed UI and supports multiple user profiles, making it perfect for individuals or families using a single device.

📌 Project Overview
-FitCoach AI provides:
-Personalized workout plans
-Custom diet suggestions
-Fitness-focused dark UI theme
-Support for multiple user profiles
-User progress tracking
-Secure login & database storage using Supabase
-The goal of this project is to create a simple, fast, and effective AI-powered fitness companion that adapts to each user's goals and lifestyle.

🛠️ Tech Stack
-This project uses:
-React + TypeScript
-Vite
-Tailwind CSS
-shadcn-ui
-Supabase (Auth + Database + Storage)

The UI is built with a dark, sleek, and fitness-oriented design.

🗄️ Supabase Integration
Supabase handles user authentication and all application data.
Key features used:

🔐 Authentication
Email/password login

Multiple profiles under one account (e.g., "My Profile", "Dad", "Friend", etc.)

🧾 Database

Stores:
-User profiles
-Fitness goals
-Workout plans
-Diet plans

📦 Storage

(If needed)
-Profile photos
-Progress images

🔒 Security
-Row Level Security (RLS) enabled
-Safe access based on user session

🌙 Dark & Fitness-Themed UI

-The entire interface is styled with:
-Dark backgrounds
-High-contrast fitness colors
-Clean typography
-Smooth animations through shadcn-ui
-It provides a premium gym-app look.

👥 Multiple Profiles Support

-Users can create and switch between multiple fitness profiles, for example:
-Personal fitness profile
-Partner / Family member profiles
-Separate profiles for bulking/cutting phases
-Each profile stores:
-Personal stats

🖼️ AI Image Generation

-Generate food images based on diet plans
-Generate workout pose images for better understanding
-Helps users see exactly how a meal or exercise should look

🔊 AI Voice Workout & Diet Guide
-AI voice reads out the complete workout plan
-Speak-out mode for hands-free training
-AI can also narrate daily diet plan
-Perfect for gym workouts, outdoor runs, or home exercises

📝 AI Report Generation (PDF)

-Automatically generate detailed fitness reports
-Includes workouts, diet plan, user stats, and weekly progress
-Export as PDF for offline viewing, sharing, or printing
-Useful for trainers, coaches, or personal progression tracking

⚙️ Running the Project Locally

 ```bash so you can paste directly into your README:

# 1. Clone the repository
git clone https://github.com/lalitkumar100/FitCoach-AI.git

# 2. Enter the project folder
cd FitCoach-AI

# 3. Install dependencies
npm install

# 4. Add your Supabase credentials in .env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_key

# 5. Start the development server
npm run dev

```
🌐 Deployment

You can deploy this project on:

Vercel

Netlify

Cloudflare Pages

Just include your Supabase environment variables in your hosting platform.

To build:

npm run build

📄 License

You can use, edit, or extend this project freely for personal or educational purposes.
