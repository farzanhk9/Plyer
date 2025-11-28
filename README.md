import time
from datetime import datetime
from plyer import notification

reminders = []

def add_reminder(text, reminder_time):
    reminders.append({
        "text": text,
        "time": reminder_time
    })
    print(f"Reminder added: '{text}' at {reminder_time}")

def check_reminders():
    while True:
        now = datetime.now().strftime("%H:%M")
        for reminder in reminders:
            if reminder["time"] == now:
                print(f"\n🔔 Reminder: {reminder['text']}\n")
                notification.notify(
                    title="Reminder",
                    message=reminder["text"],
                    timeout=10  # Notification duration in seconds
                )
                reminders.remove(reminder)
        time.sleep(30)  # checks every 30 seconds

# -------------------------
# Add your reminders here:
# -------------------------

add_reminder("Drink water", "09:00")
add_reminder("Check crypto market", "12:00")
add_reminder("Take a break", "15:00")

print("🟢 Reminder system is running...\n")
check_reminders()

