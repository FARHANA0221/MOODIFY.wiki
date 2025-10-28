# Function to log journal entry
def log_journal():
    if current_user_id is None:
        messagebox.showerror("Error", "Please log in to log a journal entry.")
        return
    # ... rest of log_journal implementation (as in original code) ...
    journal_window = tk.Toplevel(root)
    journal_window.title("Log Journal Entry")

    # Set background color for the journal window
    journal_window.configure(bg="#F2F2F2")  # Soft gray background for the journal window

    journal_label = tk.Label(journal_window, text="Write your journal entry:", font=("Arial", 17), bg="#F2F2F2")
    journal_label.pack(pady=(20, 10))

    entry_text = tk.Text(journal_window, height=10, width=40, font=("Arial", 12), bd=2, wrap="word")
    entry_text.pack(padx=20, pady=10)

    def save_entry():
        entry = entry_text.get("1.0", tk.END).strip()
        if entry:  # Check if the entry is not empty
            conn = sqlite3.connect('mindful_today.db')
            cursor = conn.cursor()
            cursor.execute("INSERT INTO journal_entries (user_id, entry) VALUES (?, ?)", (current_user_id, entry))
            conn.commit()
            conn.close()
            messagebox.showinfo("Success", "Journal entry saved successfully.")
            journal_window.destroy()
        else:
            error_label.config(text="Entry cannot be empty.")

    error_label = tk.Label(journal_window, text="", fg="red", bg="#F2F2F2")
    error_label.pack()

    save_button = tk.Button(journal_window, text="Save", command=save_entry, font=("Arial", 14), width=15, height=2,
                            bg="#4CAF50", fg="white", bd=0, relief="solid")
    save_button.pack(pady=20)
    save_button.bind("<Enter>", lambda e: save_button.config(bg="#45a049"))
    save_button.bind("<Leave>", lambda e: save_button.config(bg="#4CAF50"))





def view_journal():
    if current_user_id is None:
        messagebox.showerror("Error", "Please log in to view your journal.")
        return
    # ... rest of view_journal implementation (as in original code) ...
    journal_log_window = tk.Toplevel(root)
    journal_log_window.title("Journal Log")

    # Set background color for the journal log window
    journal_log_window.configure(bg="#F2F2F2")  # Soft gray background for the journal window

    log_label = tk.Label(journal_log_window, text="MY Journal Entries:", font=("Arial", 17), bg="#F2F2F2")
    log_label.pack(padx=20, pady=(20, 10))

    # Retrieve journal entries from the database
    conn = sqlite3.connect('mindful_today.db')
    cursor = conn.cursor()
    cursor.execute("SELECT entry, timestamp FROM journal_entries WHERE user_id = ? ORDER BY timestamp DESC",
                   (current_user_id,))
    entries = cursor.fetchall()
    conn.close()

    if entries:
        # Use a canvas for scrollability if many entries exist
        canvas = tk.Canvas(journal_log_window, bg="#F2F2F2")
        scrollbar = tk.Scrollbar(journal_log_window, orient="vertical", command=canvas.yview)
        scrollable_frame = tk.Frame(canvas, bg="#F2F2F2")

        scrollable_frame.bind(
            "<Configure>",
            lambda e: canvas.configure(
                scrollregion=canvas.bbox("all")
            )
        )

        canvas.create_window((0, 0), window=scrollable_frame, anchor="nw")
        canvas.configure(yscrollcommand=scrollbar.set)

        canvas.pack(side="left", fill="both", expand=True, padx=20)
        scrollbar.pack(side="right", fill="y")

        for idx, (entry, timestamp) in enumerate(entries, start=1):
            entry_label = tk.Label(scrollable_frame, text=f"Entry {idx} (Logged on {timestamp}):",
                                   font=("Arial", 12, "bold"), bg="#F2F2F2", wraplength=500, justify=tk.LEFT)
            entry_label.pack(pady=(10, 5), anchor='w')
            entry_text_label = tk.Label(scrollable_frame, text=entry, font=("Arial", 11), wraplength=500,
                                        justify=tk.LEFT, bg="#F2F2F2")
            entry_text_label.pack(pady=(0, 10), anchor='w')
            separator = tk.Label(scrollable_frame, text="-" * 50, bg="#F2F2F2")
            separator.pack(pady=(0, 10))
    else:
        tk.Label(journal_log_window, text="No journal entries found.", font=("Arial", 12), fg="gray",
                 bg="#F2F2F2").pack(pady=20)

    close_button = tk.Button(journal_log_window, text="Close", command=journal_log_window.destroy, font=("Arial", 14),
                             width=15, height=2, bg="#FF6347", fg="white", bd=0, relief="solid")
    close_button.pack(pady=20)
    close_button.bind("<Enter>", lambda e: close_button.config(bg="#e55347"))
    close_button.bind("<Leave>", lambda e: close_button.config(bg="#FF6347"))
