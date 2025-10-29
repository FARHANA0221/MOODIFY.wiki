def show_todo_list():
    if current_user_id is None:
        messagebox.showerror("Error", "Please log in to access your to-do list.")
        return

    todo_window = tk.Toplevel(root)
    todo_window.title("📋 My To-Do List")
    todo_window.configure(bg="#FFFFFF")
    todo_window.geometry("900x700")

    # Header
    header_frame = tk.Frame(todo_window, bg="#4CAF50", height=80)
    header_frame.pack(fill="x", padx=0, pady=0)
    header_frame.pack_propagate(False)

    tk.Label(header_frame, text="📋 My To-Do List",
             font=("Arial", 24, "bold"), bg="#4CAF50", fg="white").pack(expand=True)

    # Main Content Frame
    main_frame = tk.Frame(todo_window, bg="#FFFFFF")
    main_frame.pack(fill="both", expand=True, padx=20, pady=20)

    # Left Side - Create Task & Calendar
    left_frame = tk.Frame(main_frame, bg="#FFFFFF")
    left_frame.pack(side="left", fill="both", expand=True, padx=(0, 10))

    # Create Task Section
    create_task_frame = tk.Frame(left_frame, bg="#F8F9FA", relief="solid", bd=1, padx=15, pady=15)
    create_task_frame.pack(fill="x", pady=(0, 15))

    tk.Label(create_task_frame, text="CREATE TASK", font=("Arial", 16, "bold"),
             bg="#F8F9FA", fg="#2E8B57").pack(anchor="w", pady=(0, 10))

    # Task Name
    tk.Label(create_task_frame, text="Task Name:", font=("Arial", 11, "bold"),
             bg="#F8F9FA", fg="#333").pack(anchor="w")
    task_name_entry = tk.Entry(create_task_frame, font=("Arial", 12), width=30)
    task_name_entry.pack(fill="x", pady=(5, 10))

    # Task Description
    tk.Label(create_task_frame, text="Task Description:", font=("Arial", 11, "bold"),
             bg="#F8F9FA", fg="#333").pack(anchor="w")
    task_desc_entry = tk.Text(create_task_frame, font=("Arial", 11), height=4, width=30)
    task_desc_entry.pack(fill="x", pady=(5, 10))

    # Due Date
    tk.Label(create_task_frame, text="Due Date (YYYY-MM-DD):", font=("Arial", 11, "bold"),
             bg="#F8F9FA", fg="#333").pack(anchor="w")
    due_date_entry = tk.Entry(create_task_frame, font=("Arial", 12), width=30)
    due_date_entry.pack(fill="x", pady=(5, 10))

    def add_task():
        task_name = task_name_entry.get().strip()
        task_desc = task_desc_entry.get("1.0", tk.END).strip()
        due_date = due_date_entry.get().strip()

        if not task_name:
            messagebox.showerror("Error", "Please enter a task name!")
            return

        conn = sqlite3.connect('moodify.db')
        cursor = conn.cursor()
        cursor.execute('''INSERT INTO todo_list (user_id, task_name, task_description, due_date) 
                         VALUES (?, ?, ?, ?)''',
                       (current_user_id, task_name, task_desc, due_date))
        conn.commit()
        conn.close()

        messagebox.showinfo("Success", "Task added successfully!")
        task_name_entry.delete(0, tk.END)
        task_desc_entry.delete("1.0", tk.END)
        due_date_entry.delete(0, tk.END)
        refresh_task_list()

    add_btn = tk.Button(create_task_frame, text="➕ Add Task", command=add_task,
                        font=("Arial", 12, "bold"), bg="#4CAF50", fg="white",
                        relief="raised", bd=2, padx=20, pady=8)
    add_btn.pack(pady=10)

    # Real Calendar with Current Date
    calendar_frame = tk.Frame(left_frame, bg="#FFFFFF", relief="solid", bd=1, padx=15, pady=15)
    calendar_frame.pack(fill="both", expand=True)

    # Get current date
    now = datetime.datetime.now()
    current_year = now.year
    current_month = now.month
    current_day = now.day

    # Calendar Header
    cal_header = tk.Frame(calendar_frame, bg="#E3F2FD")
    cal_header.pack(fill="x", pady=(0, 10))

    month_year_text = f"{now.strftime('%B %Y')}"
    tk.Label(cal_header, text=month_year_text, font=("Arial", 14, "bold"),
             bg="#E3F2FD", fg="#1565C0").pack(pady=8)

    # Days of week
    days_frame = tk.Frame(calendar_frame, bg="#FFFFFF")
    days_frame.pack(fill="x")

    days = ["SUN", "MON", "TUE", "WED", "THU", "FRI", "SAT"]
    for day in days:
        tk.Label(days_frame, text=day, font=("Arial", 10, "bold"),
                 bg="#FFFFFF", fg="#666", width=8).pack(side="left")

    # Real Calendar Grid
    dates_frame = tk.Frame(calendar_frame, bg="#FFFFFF")
    dates_frame.pack(fill="both", expand=True)

    # Calculate calendar dates
    first_day = datetime.date(current_year, current_month, 1)
    first_weekday = first_day.weekday()
    first_weekday = (first_weekday + 1) % 7  # Convert to Sunday=0

    if current_month == 12:
        next_month = 1
        next_year = current_year + 1
    else:
        next_month = current_month + 1
        next_year = current_year
    last_day = datetime.date(next_year, next_month, 1) - datetime.timedelta(days=1)
    num_days = last_day.day

    # Create calendar
    day_num = 1
    for week in range(6):
        week_frame = tk.Frame(dates_frame, bg="#FFFFFF")
        week_frame.pack(fill="x")

        for day_in_week in range(7):
            if (week == 0 and day_in_week < first_weekday) or (day_num > num_days):
                tk.Label(week_frame, text="", font=("Arial", 10),
                         bg="#FFFFFF", width=8, height=2).pack(side="left")
            else:
                day_bg = "#FFFFFF"
                day_fg = "#333"

                # Highlight today
                if day_num == current_day:
                    day_bg = "#4CAF50"
                    day_fg = "white"

                day_label = tk.Label(week_frame, text=str(day_num), font=("Arial", 10),
                                     bg=day_bg, fg=day_fg, width=8, height=2,
                                     relief="solid", bd=1)
                day_label.pack(side="left")

                # Click to set due date
                def on_day_click(day=day_num):
                    due_date_entry.delete(0, tk.END)
                    due_date_entry.insert(0, f"{current_year}-{current_month:02d}-{day:02d}")

                day_label.bind("<Button-1>", lambda e, day=day_num: on_day_click(day))
                day_num += 1

    # Live Clock
    time_frame = tk.Frame(calendar_frame, bg="#F5F5F5", relief="solid", bd=1)
    time_frame.pack(fill="x", pady=(10, 0))

    def update_time():
        current_time = datetime.datetime.now().strftime("%Y-%m-%d %I:%M:%S %p")
        time_label.config(text=f"🕒 {current_time}")
        time_label.after(1000, update_time)

    time_label = tk.Label(time_frame, text="", font=("Arial", 10, "bold"),
                          bg="#F5F5F5", fg="#2E8B57")
    time_label.pack(pady=5)
    update_time()

    # Right Side - Task List
    right_frame = tk.Frame(main_frame, bg="#FFFFFF")
    right_frame.pack(side="right", fill="both", expand=True, padx=(10, 0))

    # Task List Header
    task_header = tk.Frame(right_frame, bg="#FF9800", height=50)
    task_header.pack(fill="x", pady=(0, 10))
    task_header.pack_propagate(False)

    tk.Label(task_header, text="📝 My Tasks", font=("Arial", 16, "bold"),
             bg="#FF9800", fg="white").pack(expand=True)

    # Task List with Scrollbar
    task_list_frame = tk.Frame(right_frame, bg="#FFFFFF")
    task_list_frame.pack(fill="both", expand=True)

    # Canvas and Scrollbar for tasks
    task_canvas = tk.Canvas(task_list_frame, bg="#FFFFFF", highlightthickness=0)
    scrollbar = tk.Scrollbar(task_list_frame, orient="vertical", command=task_canvas.yview)
    scrollable_task_frame = tk.Frame(task_canvas, bg="#FFFFFF")

    scrollable_task_frame.bind(
        "<Configure>",
        lambda e: task_canvas.configure(scrollregion=task_canvas.bbox("all"))
    )

    task_canvas.create_window((0, 0), window=scrollable_task_frame, anchor="nw")
    task_canvas.configure(yscrollcommand=scrollbar.set)

    task_canvas.pack(side="left", fill="both", expand=True)
    scrollbar.pack(side="right", fill="y")

    def refresh_task_list():
        # Clear existing tasks
        for widget in scrollable_task_frame.winfo_children():
            widget.destroy()

        # Fetch tasks from database
        conn = sqlite3.connect('moodify.db')
        cursor = conn.cursor()
        cursor.execute('''SELECT id, task_name, task_description, due_date, completed 
                         FROM todo_list WHERE user_id = ? ORDER BY created_at DESC''',
                       (current_user_id,))
        tasks = cursor.fetchall()
        conn.close()

        if not tasks:
            tk.Label(scrollable_task_frame, text="No tasks yet. Create your first task!",
                     font=("Arial", 12), bg="#FFFFFF", fg="#666", pady=20).pack()
            return

        for task in tasks:
            task_id, task_name, task_desc, due_date, completed = task

            task_card = tk.Frame(scrollable_task_frame, bg="#F8F9FA", relief="solid", bd=1, padx=15, pady=10)
            task_card.pack(fill="x", pady=5)

            # Task completion checkbox
            completed_var = tk.BooleanVar(value=completed)

            def toggle_completion(task_id=task_id, var=completed_var):
                conn = sqlite3.connect('moodify.db')
                cursor = conn.cursor()
                cursor.execute('''UPDATE todo_list SET completed = ? WHERE id = ?''',
                               (var.get(), task_id))
                conn.commit()
                conn.close()
                refresh_task_list()

            check_btn = tk.Checkbutton(task_card, variable=completed_var,
                                       command=toggle_completion, bg="#F8F9FA")
            check_btn.pack(side="left", padx=(0, 10))

            # Task details
            details_frame = tk.Frame(task_card, bg="#F8F9FA")
            details_frame.pack(side="left", fill="x", expand=True)

            # Task name with strikethrough if completed
            task_name_font = ("Arial", 12, "bold")
            if completed:
                task_name_font = ("Arial", 12, "bold", "overstrike")

            tk.Label(details_frame, text=task_name, font=task_name_font,
                     bg="#F8F9FA", fg="#333", anchor="w").pack(fill="x")

            # Task description
            if task_desc:
                desc_font = ("Arial", 10)
                if completed:
                    desc_font = ("Arial", 10, "overstrike")

                tk.Label(details_frame, text=task_desc, font=desc_font,
                         bg="#F8F9FA", fg="#666", wraplength=300, justify="left").pack(fill="x")

            # Due date
            if due_date:
                date_font = ("Arial", 9, "bold")
                if completed:
                    date_font = ("Arial", 9, "bold", "overstrike")

                tk.Label(details_frame, text=f"📅 Due: {due_date}", font=date_font,
                         bg="#F8F9FA", fg="#FF6B6B").pack(anchor="w")

            # Delete button
            def delete_task(task_id=task_id):
                conn = sqlite3.connect('moodify.db')
                cursor = conn.cursor()
                cursor.execute('''DELETE FROM todo_list WHERE id = ?''', (task_id,))
                conn.commit()
                conn.close()
                refresh_task_list()

            del_btn = tk.Button(task_card, text="🗑️", command=delete_task,
                                font=("Arial", 10), bg="#FF6B6B", fg="white",
                                relief="flat", bd=1)
            del_btn.pack(side="right", padx=(10, 0))

        # Update scrollregion
        task_canvas.configure(scrollregion=task_canvas.bbox("all"))

    # Initial load of tasks
    refresh_task_list()

    # Make window scrollable with mouse wheel
    def on_mousewheel(event):
        task_canvas.yview_scroll(int(-1 * (event.delta / 120)), "units")

    task_canvas.bind_all("<MouseWheel>", on_mousewheel)

    # Update scrollregion after everything is drawn
    todo_window.update()
    task_canvas.configure(scrollregion=task_canvas.bbox("all"))
# **User Feature**

# Function to show user features (e.g., log mood, log journal, etc.)
def show_user_features():
    global tip_label
    if current_user_id is None:
        messagebox.showerror("Error", "Authentication failed. Please log in.")
        initial_interface()
        return

    # Clear existing widgets
    for widget in root.winfo_children():
        widget.destroy()

    root.configure(bg="#F5F7FA")  # Light gray background

    # Header Section
    header_frame = tk.Frame(root, bg="#2E8B57", height=100)
    header_frame.pack(fill="x", padx=0, pady=0)
    header_frame.pack_propagate(False)

    # Welcome message
    welcome_label = tk.Label(header_frame,
                             text="🎉 Welcome to Your Wellness Dashboard",
                             font=("Arial", 20, 'bold'),
                             bg="#2E8B57",
                             fg="white")
    welcome_label.pack(expand=True)

    subtitle_label = tk.Label(header_frame,
                              text="Your emotional wellness journey starts here",
                              font=("Arial", 12),
                              bg="#2E8B57",
                              fg="#E0FFFF")
    subtitle_label.pack(pady=(0, 15))

    # Main Content Area
    main_frame = tk.Frame(root, bg="#F5F7FA")
    main_frame.pack(fill="both", expand=True, padx=30, pady=30)

    # Features Grid (2x3 layout)
    features_grid = tk.Frame(main_frame, bg="#F5F7FA")
    features_grid.pack(expand=True)

    # Feature cards data
    features = [
        {
            "icon": "📊",
            "title": "Track Mood",
            "description": "Log your daily emotional state and track patterns",
            "command": log_mood,
            "color": "#4CAF50"
        },
        {
            "icon": "📝",
            "title": "Write Journal",
            "description": "Express your thoughts in your personal digital diary",
            "command": log_journal,
            "color": "#2196F3"
        },
        {
            "icon": "📈",
            "title": "Mood Graph",
            "description": "Visualize your emotional trends over time",
            "command": visualize_mood,
            "color": "#FF9800"
        },
        {
            "icon": "📋",
            "title": "My Journal",
            "description": "Review your past journal entries and reflections",
            "command": view_journal,
            "color": "#9C27B0"
        },
        {
            "icon": "💡",
            "title": "Daily Tips",
            "description": "Get personalized wellness tips and guidance",
            "command": show_daily_tip_window,
            "color": "#00BCD4"
        },
        {
            "icon": "📋",
            "title": "To-Do List",
            "description": "Manage your tasks and stay organized",
            "command": show_todo_list,
            "color": "#607D8B"
        }
    ]

    # Create feature cards in grid
    for i, feature in enumerate(features):
        row = i // 3  # 3 columns per row
        col = i % 3

        # Create card frame
        card_frame = tk.Frame(features_grid,
                              bg="white",
                              relief="raised",
                              bd=2,
                              highlightbackground="#E0E0E0",
                              highlightthickness=1,
                              width=200,
                              height=180)
        card_frame.grid(row=row, column=col, padx=15, pady=15, sticky="nsew")
        card_frame.pack_propagate(False)

        # Card content
        content_frame = tk.Frame(card_frame, bg="white")
        content_frame.pack(fill="both", expand=True, padx=15, pady=15)

        # Icon with colored background
        icon_frame = tk.Frame(content_frame, bg=feature["color"], width=50, height=50)
        icon_frame.pack(pady=(0, 10))
        icon_frame.pack_propagate(False)

        icon_label = tk.Label(icon_frame,
                              text=feature["icon"],
                              font=("Arial", 20),
                              bg=feature["color"],
                              fg="white")
        icon_label.pack(expand=True)

        # Title
        title_label = tk.Label(content_frame,
                               text=feature["title"],
                               font=("Arial", 16, "bold"),
                               bg="white",
                               fg="#333")
        title_label.pack(pady=(0, 5))

        # Description
        desc_label = tk.Label(content_frame,
                              text=feature["description"],
                              font=("Arial", 10),
                              bg="white",
                              fg="#666",
                              wraplength=160,
                              justify="center")
        desc_label.pack(pady=(0, 10))

        # Button
        action_btn = tk.Button(content_frame,
                               text="Open →",
                               command=feature["command"],
                               font=("Arial", 10, "bold"),
                               bg=feature["color"],
                               fg="white",
                               relief="flat",
                               bd=0,
                               padx=15,
                               pady=5)
        action_btn.pack()

        # Hover effects
        def on_enter(e, frame=card_frame, btn=action_btn, color=feature["color"]):
            frame.configure(highlightbackground=color, highlightthickness=2)
            btn.config(bg=self.darken_color(color, 0.2))
            card_frame.config(cursor="hand2")

        def on_leave(e, frame=card_frame, btn=action_btn, color=feature["color"]):
            frame.configure(highlightbackground="#E0E0E0", highlightthickness=1)
            btn.config(bg=color)

        card_frame.bind("<Enter>", on_enter)
        card_frame.bind("<Leave>", on_leave)
        action_btn.bind("<Enter>", on_enter)
        action_btn.bind("<Leave>", on_leave)

        # Click functionality
        card_frame.bind("<Button-1>", lambda e, cmd=feature["command"]: cmd())
        icon_frame.bind("<Button-1>", lambda e, cmd=feature["command"]: cmd())
        title_label.bind("<Button-1>", lambda e, cmd=feature["command"]: cmd())
        desc_label.bind("<Button-1>", lambda e, cmd=feature["command"]: cmd())

    # Configure grid weights for responsiveness
    for i in range(3):
        features_grid.columnconfigure(i, weight=1)
    for i in range(2):
        features_grid.rowconfigure(i, weight=1)

    # Footer with logout
    footer_frame = tk.Frame(root, bg="#2E8B57", height=60)
    footer_frame.pack(fill="x", side="bottom")
    footer_frame.pack_propagate(False)

    def logout():
        global current_user_id
        current_user_id = None
        messagebox.showinfo("Logout", "You have been logged out.")
        initial_interface()

    logout_button = tk.Button(footer_frame,
                              text="🚪 Logout",
                              command=logout,
                              font=("Arial", 12, "bold"),
                              bg="#FF6B6B",
                              fg="white",
                              relief="raised",
                              bd=2,
                              padx=20,
                              pady=8)
    logout_button.pack(pady=10)

    # Add hover effect to logout button
    def on_logout_enter(e):
        logout_button.config(bg="#FF5252", cursor="hand2")

    def on_logout_leave(e):
        logout_button.config(bg="#FF6B6B")

    logout_button.bind("<Enter>", on_logout_enter)
    logout_button.bind("<Leave>", on_logout_leave)


# Helper function for darkening colors (add this with your other functions)
def darken_color(hex_color, factor=0.2):
    """Darken a hex color by a given factor"""
    hex_color = hex_color.lstrip('#')
    rgb = tuple(int(hex_color[i:i + 2], 16) for i in (0, 2, 4))
    darker_rgb = tuple(max(0, int(c * (1 - factor))) for c in rgb)
    return f"#{darker_rgb[0]:02x}{darker_rgb[1]:02x}{darker_rgb[2]:02x}"
