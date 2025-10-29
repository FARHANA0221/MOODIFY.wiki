import tkinter as tk
from tkinter import messagebox
import sqlite3
import random



# Create the main Tkinter window
root = tk.Tk()
root.title("Moodify-Your Emotional Companion!")
window_width = 900
window_height = 700
root.configure(bg="#D0E8F2")  # Background color (light blue)

# Calculate position for centering
screen_width = root.winfo_screenwidth()
screen_height = root.winfo_screenheight()

x_coordinate = int((screen_width / 2) - (window_width / 2))
y_coordinate = int((screen_height / 2) - (window_height / 2))

# Set the geometry of the window
root.geometry(f"{window_width}x{window_height}+{x_coordinate}+{y_coordinate}")



def create_database():
    conn = sqlite3.connect('moodify.db')
    cursor = conn.cursor()

    cursor.execute(''' 
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE,
            password TEXT
        )
    ''')

    cursor.execute(''' 
        CREATE TABLE IF NOT EXISTS mood_logs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            mood TEXT,
            notes TEXT,
            timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
            FOREIGN KEY(user_id) REFERENCES users(id)
        )
    ''')

    cursor.execute(''' 
        CREATE TABLE IF NOT EXISTS journal_entries (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            entry TEXT,
            timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
            FOREIGN KEY(user_id) REFERENCES users(id)
        )
    ''')


    cursor.execute('''
          CREATE TABLE IF NOT EXISTS mental_health_professionals (
              id INTEGER PRIMARY KEY AUTOINCREMENT,
               name TEXT NOT NULL,
               specialization TEXT NOT NULL,
             area_of_expertise TEXT
  )


    ''')
    cursor.execute('''
        INSERT INTO mental_health_professionals 
        (name, specialization, area_of_expertise) 
        VALUES 
        ("Dr. Aisha Khan", "Psychologist", "Anxiety, Depression"),
        ("Dr. John Doe", "Psychiatrist",  "Addiction, Stress"),
        ("Dr. Maria Smith", "Counselor",  "Child Therapy, Parenting");
    ''')
    cursor.execute(''' 
        CREATE TABLE IF NOT EXISTS todo_list (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            task_name TEXT NOT NULL,
            task_description TEXT,
            due_date TEXT,
            completed BOOLEAN DEFAULT FALSE,
            created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
            FOREIGN KEY(user_id) REFERENCES users(id)
        )
    ''')

    conn.commit()
    conn.close()


create_database()


# Doctor Suggestion Function
def suggest_doctors(mood):
    mood_doctor_mapping = {
         "Sad 😔": ["Depression", "Anxiety"],
        "Anxious 😰": ["Anxiety", "Stress"],
        "Stressed 😣": ["Stress"],
        "Happy 😊": [],
        "Calm 😌": []
    }

    conn = sqlite3.connect('moodify.db')
    cursor = conn.cursor()
    areas = mood_doctor_mapping.get(mood, [])

    if not areas:
        conn.close()
        return "No specific recommendations for this mood.", []

    query = "SELECT name, specialization FROM mental_health_professionals WHERE "
    query += " OR ".join(["area_of_expertise LIKE ?" for _ in areas])
    cursor.execute(query, [f"%{area}%" for area in areas])
    unique_doctors = set(cursor.fetchall())
    conn.close()

    if unique_doctors:
        doctor_list = "\n".join([f"• {name} ({spec})" for name, spec in unique_doctors])
        message = (
            f"\nBased on feeling **{mood}**, you may benefit from consulting professionals in "
            f"related fields (e.g., {', '.join(areas)}):\n\n{doctor_list}"
        )
        return message, [name for name, spec in unique_doctors]
    else:
        return "\nNo doctor recommendations available for this mood.", []


# Quran Surah Recommendation
def show_quran_surah_recommendation(mood):
    surah_window = tk.Toplevel(root)
    surah_window.title("Quran Surah Recommendation")
    surah_window.configure(bg="#FFF8E1")
    surah_window.geometry("700x750")

    tk.Label(
        surah_window,
        text="🌙 Quranic Guidance for Your Emotional Wellbeing 🌙",
        font=("Arial", 18, "bold"),
        bg="#FFF8E1",
        fg="#2E8B57"
    ).pack(pady=20)

    surah_recommendations = {
        "Sad 😔": [
            ("Surah Ad-Duha (93)", "Reminds you that after hardship comes relief and Allah never abandons you."),
            ("Surah Al-Inshirah (94)", "Encourages patience and gives hope after sadness.")
        ],
        "Anxious 😰": [
            ("Surah Ar-Rahman (55)", "Focuses your heart on Allah’s endless mercy and calms anxiety."),
            ("Surah Al-Baqarah (2:286)", "Teaches that Allah does not burden a soul beyond its capacity.")
        ],
        "Stressed 😣": [
            ("Surah Al-Ra’d (13:28)",
             "Those who believe and whose hearts find rest in the remembrance of Allah — indeed, in the remembrance of Allah do hearts find rest."),

            ("Surah Al-A’la (87)",
             "Reciting this Surah helps calm your thoughts and reminds you to focus on what truly matters — Allah’s greatness and ease after struggle.")
        ],

        "Happy 😊": [
            ("Surah Al-Fatiha (1)", "Gratitude and praise to Allah — perfect for moments of joy."),
            ("Surah Ar-Rahman (55)", "Reflects on blessings and inspires thankfulness.")
        ],
        "Calm 😌": [
            ("Surah Al-Fajr (89:27-30)", "‘O tranquil soul, return to your Lord...’ — perfect reflection for peace."),
            ("Surah Al-Ikhlas (112)", "Reinforces inner calm through remembrance of Allah’s unity.")
        ]
    }

    surahs = surah_recommendations.get(mood, [])
    if not surahs:
        tk.Label(surah_window, text="No Surah recommendations for this mood.", font=("Arial", 14),
                 bg="#FFF8E1", fg="#333").pack(pady=20)
    else:
        for name, reason in surahs:
            text = f"• {name}\n  ➤ {reason}"
            tk.Label(surah_window, text=text, font=("Arial", 14), wraplength=600,
                     justify=tk.LEFT, bg="#FFF8E1", fg="#333").pack(anchor="w", padx=40, pady=10)

    tk.Button(surah_window, text="Close", command=surah_window.destroy,
              font=("Arial", 14), bg="#FF6347", fg="white", relief="raised", bd=5).pack(pady=30)


# Mood-based Functions
def show_motivational_speech():
    speech_window = tk.Toplevel(root)
    speech_window.title("Support for Sadness")
    speech_window.configure(bg="skyblue")

    speeches = [
        "It's okay to feel sad sometimes. Remember, every storm passes. 🌈💖",
        "You are stronger than you think. 💪🌿",
        "Sadness is a part of life, but it does not define you. 🌟"
    ]
    selected = random.choice(speeches)
    doctor_message, _ = suggest_doctors("Sad 😔")

    full_message = f"{selected}\n\n{'-' * 50}\n{doctor_message}"
    tk.Label(speech_window, text=full_message, font=("Arial", 15), wraplength=500, justify=tk.LEFT,
             bg="skyblue", padx=20, pady=20).pack(padx=20, pady=20)

    tk.Button(speech_window, text="See Quran Surah Recommendation",
              command=lambda: show_quran_surah_recommendation("Sad 😔"),
              font=("Arial", 14), bg="#4CAF50", fg="white", bd=0, relief="solid").pack(pady=10)

    tk.Button(speech_window, text="Close", command=speech_window.destroy,
              font=("Arial", 14), bg="#FF6347", fg="white", bd=0, relief="solid").pack(pady=20)


def show_anxiety_support():
    window = tk.Toplevel(root)
    window.title("Anxiety Support")
    window.configure(bg="#B2F0B2")
    window.geometry("700x750")

    message = ("Feeling anxious? Remember to breathe. Recovery is possible with treatment such as:")
    options = ["Mindfulness", "Relaxation Techniques", "Exercise", "Cognitive Therapy"]

    doctor_message, _ = suggest_doctors("Anxious 😰")
    full_message = f"{message}\n\n" + "\n".join([f"• {opt}" for opt in options]) + "\n\n" + ("-" * 50) + doctor_message

    tk.Label(window, text=full_message, font=("Arial", 14), wraplength=600,
             justify=tk.LEFT, bg="#B2F0B2").pack(padx=40, pady=20)

    tk.Button(window, text="See Quran Surah Recommendation",
              command=lambda: show_quran_surah_recommendation("Anxious 😰"),
              font=("Arial", 14), bg="#4CAF50", fg="white", bd=0, relief="solid").pack(pady=10)

    tk.Button(window, text="Close", command=window.destroy,
              font=("Arial", 14), bg="#FF6347", fg="white", relief="raised", bd=5).pack(pady=15)


def show_stress_relief():
    window = tk.Toplevel(root)
    window.title("Stress Relief Support")
    window.configure(bg="#B0E0E6")

    message = ("Feeling stressed? Try:\n"
               "1. Deep breathing 🌿\n"
               "2. A short walk 🍃\n"
               "3. Listening to music 🎶\n")
    doctor_message, _ = suggest_doctors("Stressed 😣")
    full_message = message + ("-" * 50) + doctor_message

    tk.Label(window, text=full_message, font=("Arial", 15), wraplength=450,
             justify=tk.LEFT, bg="#B0E0E6").pack(padx=20, pady=20)

    tk.Button(window, text="See Quran Surah Recommendation",
              command=lambda: show_quran_surah_recommendation("Stressed 😣"),
              font=("Arial", 14), bg="#4CAF50", fg="white", bd=0, relief="solid").pack(pady=10)

    tk.Button(window, text="Close", command=window.destroy,
              font=("Arial", 14), width=20, height=2, bg="#FF6347",
              fg="white", bd=0, relief="solid").pack(pady=20)


def show_happy_message():
    msg_window = tk.Toplevel(root)
    msg_window.title("Happiness Support")
    msg_window.configure(bg="#FFFACD")

    happy_messages = [
        "Your happiness is contagious! Keep spreading joy! 😄💫",
        "Celebrate this moment, and let it fuel your dreams! 🎉🌠",
        "Your joy lights up the world. Keep shining! ✨"
    ]
    tk.Label(msg_window, text=random.choice(happy_messages),
             font=("Arial", 15), wraplength=400, justify=tk.CENTER,
             bg="#FFFACD").pack(padx=20, pady=20)
    tk.Button(msg_window, text="See Quran Surah Recommendation",
              command=lambda: show_quran_surah_recommendation("Happy 😊"),
              font=("Arial", 14), bg="#4CAF50", fg="white", bd=0, relief="solid").pack(pady=10)
    tk.Button(msg_window, text="Close", command=msg_window.destroy,
              font=("Arial", 14), bg="#FF6347", fg="white", bd=0, relief="solid").pack(pady=20)


def show_calm_support():
    calm_window = tk.Toplevel(root)
    calm_window.title("Embrace Your Calm")
    calm_window.configure(bg="#E6E6FA")
    message = ("It's wonderful that you're feeling calm! 🌸\n\n"
               "1. Reflect on what helped you feel calm.\n"
               "2. Write 3 things you're grateful for. ✍️💖\n"
               "3. Breathe deeply and stay mindful. 🌿✨")
    tk.Label(calm_window, text=message, font=("Arial", 15), wraplength=400,
             justify=tk.LEFT, bg="#E6E6FA").pack(padx=20, pady=20)
    tk.Button(calm_window, text="See Quran Surah Recommendation",
              command=lambda: show_quran_surah_recommendation("Calm 😌"),
              font=("Arial", 14), bg="#4CAF50", fg="white", bd=0, relief="solid").pack(pady=10)
    tk.Button(calm_window, text="Close", command=calm_window.destroy,
              font=("Arial", 14), bg="#FF6347", fg="white", bd=0, relief="solid").pack(pady=20)


# Mood Logging
def log_mood():
    mood_window = tk.Toplevel(root)
    mood_window.title("Log Mood")
    mood_window.geometry("700x800")
    mood_window.configure(bg="cadetblue")

    tk.Label(mood_window, text="Track your mood today!", font=("Arial", 19),
             bg="lightblue").pack(pady=10)
    tk.Label(mood_window, text="How are you feeling today?", font=("Arial", 15),
             bg="lightblue").pack(pady=10)

    mood_var = tk.StringVar(value="Happy")
    moods = ["Happy 😊", "Sad 😔", "Stressed 😣", "Anxious 😰", "Calm 😌"]

    for mood in moods:
        tk.Radiobutton(mood_window, text=mood, variable=mood_var, value=mood,
                       font=("Arial", 15), bg="#E6E6FA").pack(anchor="w", padx=30,pady=10)

    notes_entry = tk.Text(mood_window, height=10, width=40, font=("Arial", 12))
    notes_entry.pack(padx=20, pady=20)

    def save_mood():
        mood = mood_var.get()
        conn = sqlite3.connect('moodify.db')
        cursor = conn.cursor()
        cursor.execute("INSERT INTO mood_logs (user_id, mood, notes) VALUES (?, ?, ?)",
                       (current_user_id, mood, notes_entry.get('1.0', tk.END)))
        conn.commit()
        conn.close()

        if mood == "Sad 😔":
            show_motivational_speech()
        elif mood == "Anxious 😰":
            show_anxiety_support()
        elif mood == "Stressed 😣":
            show_stress_relief()
        elif mood == "Happy 😊":
            show_happy_message()
        elif mood ==  "Calm 😌":
            show_calm_support()
        mood_window.destroy()

    tk.Button(mood_window, text="Save Mood", command=save_mood,
              font=("Arial", 15), bg="#FF6347", fg="white", bd=0, relief="solid").pack(pady=20)

# visualize mood
def visualize_mood():
    if current_user_id is None:
        messagebox.showerror("Error", "Please log in to visualize mood trends.")
        return
    # ... rest of visualize_mood implementation (as in original code) ...
    conn = sqlite3.connect('moodify.db')
    cursor = conn.cursor()
    cursor.execute("SELECT mood, COUNT(*) FROM mood_logs WHERE user_id = ? GROUP BY mood", (current_user_id,))
    mood_data = cursor.fetchall()
    conn.close()

    if mood_data:
        moods = [row[0] for row in mood_data]
        counts = [row[1] for row in mood_data]

        plt.figure(figsize=(8, 6))
        plt.bar(moods, counts, color=['#FFC300', '#FF5733', '#C70039', '#900C3F', '#581845'])
        plt.xlabel('Mood')
        plt.ylabel('Count')
        plt.title('Mood Trends')
        plt.show()
    else:
        messagebox.showinfo("No Data", "No mood data available to visualize.")


