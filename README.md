import sqlite3
from datetime import datetime
from apscheduler.schedulers.background import BackgroundScheduler
from telegram import Update
from telegram.ext import Updater, CommandHandler, CallbackContext

# --- Database Setup ---
conn = sqlite3.connect("tasks.db", check_same_thread=False)
cursor = conn.cursor()
cursor.execute("""
CREATE TABLE IF NOT EXISTS tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    task_text TEXT NOT NULL,
    task_time TEXT NOT NULL,
    status TEXT DEFAULT 'pending'
)
""")
conn.commit()

# --- Scheduler Setup ---
scheduler = BackgroundScheduler()
scheduler.start()

# --- Bot Command Handlers ---

def add_task(update: Update, context: CallbackContext):
    user_id = update.effective_user.id
    text = ' '.join(context.args)
    
    if " at " not in text:
        update.message.reply_text("Please use format: /add <task> at <HH:MM>")
        return
    
    task_text, task_time_str = text.rsplit(" at ", 1)
    
    try:
        task_time = datetime.strptime(task_time_str, "%H:%M").time()
        now = datetime.now()
        task_datetime = datetime.combine(now.date(), task_time)
        if task_datetime < now:
            task_datetime = datetime.combine(now.date(), task_time)
            # Schedule for next day if time has passed
            task_datetime = task_datetime.replace(day=now.day + 1)
    except ValueError:
        update.message.reply_text("Time format should be HH:MM")
        return

    cursor.execute(
        "INSERT INTO tasks (user_id, task_text, task_time) VALUES (?, ?, ?)",
        (user_id, task_text, task_datetime.strftime("%Y-%m-%d %H:%M"))
    )
    conn.commit()
    task_id = cursor.lastrowid

    # Schedule notification
    scheduler.add_job(
        send_task_notification,
        'date',
        run_date=task_datetime,
        args=[context, update.effective_chat.id, task_id, task_text]
    )

    update.message.reply_text(f"Task added: {task_text} at {task_time_str}")

def tasks_list(update: Update, context: CallbackContext):
    user_id = update.effective_user.id
    cursor.execute("SELECT id, task_text, task_time FROM tasks WHERE user_id=? AND status='pending'", (user_id,))
    tasks = cursor.fetchall()
    if not tasks:
        update.message.reply_text("You have no tasks.")
        return
    
    message = "Your tasks:\n"
    for i, (task_id, text, time) in enumerate(tasks, start=1):
        message += f"{i}. {text} at {time}\n"
    update.message.reply_text(message)

def delete_task(update: Update, context: CallbackContext):
    user_id = update.effective_user.id
    if not context.args or not context.args[0].isdigit():
        update.message.reply_text("Please specify the task number to delete: /delete <task number>")
        return

    task_number = int(context.args[0])
    cursor.execute("SELECT id FROM tasks WHERE user_id=? AND status='pending'", (user_id,))
    tasks = cursor.fetchall()
    if task_number < 1 or task_number > len(tasks):
        update.message.reply_text("Invalid task number.")
        return
    
    task_id = tasks[task_number - 1][0]
    cursor.execute("DELETE FROM tasks WHERE id=?", (task_id,))
    conn.commit()
    update.message.reply_text("Task deleted successfully.")

# --- Notification Function ---
def send_task_notification(context: CallbackContext, chat_id, task_id, task_text):
    context.bot.send_message(chat_id=chat_id, text=f"⏰ Reminder: {task_text}")
    cursor.execute("UPDATE tasks SET status='done' WHERE id=?", (task_id,))
    conn.commit()

# --- Main Bot Setup ---
def main():
    TOKEN = "YOUR_TELEGRAM_BOT_TOKEN"  # <-- Replace with your bot token
    updater = Updater(TOKEN)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("add", add_task))
    dp.add_handler(CommandHandler("tasks", tasks_list))
    dp.add_handler(CommandHandler("delete", delete_task))

    print("Bot is running...")
    updater.start_polling()
    updater.idle()

if __name__ == "__main__":
    main()
