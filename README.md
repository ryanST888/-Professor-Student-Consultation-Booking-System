import os
from datetime import datetime

BOOKINGS_FILE = "bookings.txt"
VALID_DAYS = ["monday", "tuesday", "wednesday", "thursday", "friday", "saturday", "sunday"]


def clear_screen():
    """Clear the console window (Windows only)."""
    os.system("cls" if os.name == "nt" else "clear")
    


def validate_day(day: str) -> bool:
    """Return True when the provided day is valid."""
    return day.lower() in VALID_DAYS


def validate_time(time_input: str) -> bool:
    """Validate time format (HH:MM AM/PM or HH:MM)."""
    formats = ["%I:%M %p", "%H:%M", "%I:%M%p"]
    for fmt in formats:
        try:
            datetime.strptime(time_input.strip(), fmt)
            return True
        except ValueError:
            continue
    return False


def format_day(day: str) -> str:
    """Capitalize first letter of day."""
    return day.capitalize()


def read_slots():
    """Read time slots from txt file."""
    time_slots = {}
    if not os.path.exists(BOOKINGS_FILE):
        return time_slots

    try:
        with open(BOOKINGS_FILE, "r", encoding="utf-8") as file:
            for line in file:
                line = line.strip()
                if not line:
                    continue
                parts = line.split("|")
                if len(parts) != 3:
                    continue
                day = parts[0].strip()
                time = parts[1].strip()
                student = parts[2].strip()
                time_slots[(day, time)] = None if student == "Available" else student
    except Exception as exc:
        print(f"Error reading file: {exc}")

    return time_slots


def write_slots(time_slots):
    """Write time slots to txt file."""
    try:
        with open(BOOKINGS_FILE, "w", encoding="utf-8") as file:
            for (day, time), student in sorted(time_slots.items()):
                student_name = "Available" if student is None else student
                file.write(f"{day}|{time}|{student_name}\n")
        print(f" Data saved to '{BOOKINGS_FILE}'")
    except Exception as exc:
        print(f"Error writing file: {exc}")


def display_slots(available_only=False):
    """Display time slots in a formatted table."""
    time_slots = read_slots()

    if not time_slots:
        print("\n❌ No time slots available yet.\n")
        return

    print("\n" + "=" * 60)
    print(f"{'DAY':<15} {'TIME':<15} {'STATUS':<30}")
    print("=" * 60)

    for (day, time), student in sorted(time_slots.items()):
        if available_only and student is not None:
            continue

        status = f"✓ Booked by: {student}" if student else "✅ Available"
        print(f"{day:<15} {time:<15} {status:<30}")

    print("=" * 60 + "\n")


def professor_upload():
    """Allow professor to upload available slots."""
    clear_screen()
    print("\n PROFESSOR: Upload Available Time Slots\n")

    time_slots = read_slots()

    while True:
        day = input("Enter the day (e.g., Monday): ").strip()
        if not validate_day(day):
            print("❌ Invalid day! Please enter a valid day (Monday-Sunday).\n")
            continue

        day = format_day(day)
        time = input("Enter the time (e.g., 2:00 PM or 14:00): ").strip()

        if not validate_time(time):
            print("❌ Invalid time format! Use formats like '2:00 PM' or '14:00'.\n")
            continue

        slot_key = (day, time)

        if slot_key in time_slots:
            print(f"⚠️  This slot already exists! Current status: {time_slots[slot_key]}\n")
            continue

        time_slots[slot_key] = None
        print(f" Slot added: {day} at {time}\n")

        more = input("Add more time slots? (y/n): ").strip().lower()
        if more != "y":
            break

    write_slots(time_slots)

    print("\n Current available slots:")
    display_slots()
    input("Press Enter to return to menu...")


def student_book():
    """Allow students to book available time slots."""
    clear_screen()
    print("\n🎓 STUDENT: Book a Time Slot\n")

    print(f"📂 Reading available slots from '{BOOKINGS_FILE}'...\n")
    time_slots = read_slots()

    if not time_slots:
        print("❌ No time slots available yet. Please ask the professor to add slots first.\n")
        input("Press Enter to return to menu...")
        return

    print("Available slots:")
    display_slots(available_only=True) #only show available slots

    available_count = sum(1 for student in time_slots.values() if student is None)
    '''
    available_count = 0  # Start with a counter of 0
for student in time_slots.values():  # Loop through all slot values
    if student is None:  # Check if slot is available
        available_count += 1  # Add 1 to the counter
        '''
    if available_count == 0:
        print("❌ All slots are currently booked!\n")
        input("Press Enter to return to menu...")
        return

    while True:
        name = input("Enter your name: ").strip()
        if not name:
            print("❌ Name cannot be empty!\n")
            continue

        day = input("Enter the day you want to book: ").strip()
        if not validate_day(day):
            print("❌ Invalid day!\n")
            continue

        day = format_day(day)
        time = input("Enter the time you want to book: ").strip()

        slot_key = (day, time)

        if slot_key not in time_slots:
            print("❌ This slot doesn't exist! Please choose from available slots.\n")
            continue

        if time_slots[slot_key] is not None:
            print(f"❌ This slot is already booked by {time_slots[slot_key]}!\n")
            continue

        time_slots[slot_key] = name
        write_slots(time_slots)

        print(f"\n✅ SUCCESS! Slot booked for {name} on {day} at {time}\n")

        more = input("Book another slot? (y/n): ").strip().lower()
        if more != "y":
            break

        time_slots = read_slots()
        print("\nRemaining available slots:")
        display_slots(available_only=True)

    input("\nPress Enter to return to menu...")


def check_booking():
    """Display all bookings and available slots."""
    clear_screen()
    print("\n📅 ALL TIME SLOTS\n")
    display_slots()

    time_slots = read_slots()
    booked = [(day, time, student) for (day, time), student in time_slots.items() if student]
    '''booked = []  
for (day, time), student in time_slots.items():  
    if student:  
        booked.append((day, time, student)) '''
    available = [(day, time) for (day, time), student in time_slots.items() if not student]
    '''
   available = []  
for (day, time), student in time_slots.items(): 
    if not student: 
        available.append((day, time)) 
    '''
    print(f"📊 Summary: {len(booked)} booked, {len(available)} available\n")

    input("Press Enter to return to menu...")


def cancel_booking():
    """Allow students to cancel their bookings."""
    clear_screen()
    print("\n🚫 CANCEL A BOOKING\n")

    time_slots = read_slots()
    booked_slots = {k: v for k, v in time_slots.items() if v is not None}
    '''
    booked_slots = {}  # Empty dict to store booked slots
    for k, v in time_slots.items():  # Loop through original dict's key-value pairs
    if v is not None:  # Keep only entries where the value is NOT None (booked)
        booked_slots[k] = v  # Add the key-value pair to the new dict
    '''
    if not booked_slots:
        print("❌ No bookings to cancel.\n")
        input("Press Enter to return to menu...")
        return
#9:46
    print("Current bookings:")
    print("=" * 60)
    for i, ((day, time), student) in enumerate(booked_slots.items(), 1):
        print(f"{i}. {day} at {time} - Booked by: {student}")
    print("=" * 60 + "\n")

    name = input("Enter your name to cancel booking: ").strip()
    user_bookings = [(slot, student) for slot, student in booked_slots.items() if student.lower() == name.lower()]

    if not user_bookings:
        print(f"❌ No bookings found for '{name}'.\n")
        input("Press Enter to return to menu...")
        return

    print("\nYour bookings:")
    for i, ((day, time), _) in enumerate(user_bookings, 1):
        print(f"{i}. {day} at {time}")

    try:
        choice = int(input("\nEnter number to cancel (0 to go back): "))
        if choice == 0:
            return
        if 1 <= choice <= len(user_bookings):
            slot_to_cancel = user_bookings[choice - 1][0]
            time_slots[slot_to_cancel] = None
            write_slots(time_slots)
            print("\n✅ Booking cancelled successfully!\n")
        else:
            print("❌ Invalid choice!\n")
    except ValueError:
        print("❌ Please enter a valid number!\n")

    input("Press Enter to return to menu...")


def display_menu():
    """Display the main menu."""
    clear_screen()
    print("\n" + "=" * 60)
    print("     📚 PROFESSOR-STUDENT BOOKING SYSTEM")
    print("=" * 60)
    print("\n1. 👨‍🏫 Professor: Upload Available Slots")
    print("2. 🎓 Student: Book a Time Slot")
    print("3. 📅 View All Bookings")
    print("4. 🚫 Cancel a Booking")
    print("5. ❌ Exit")
    print("\n" + "=" * 60)


def main():
    """Main program loop."""
    while True:
        display_menu()

        try:
            choice = input("\nChoose an option (1-5): ").strip()

            if choice == "1":
                professor_upload()
            elif choice == "2":
                student_book()
            elif choice == "3":
                check_booking()
            elif choice == "4":
                cancel_booking()
            elif choice == "5":
                clear_screen()
                print("\n👋 Thank you for using the booking system. Goodbye!\n")
                break
            else:
                print("\n❌ Invalid option! Please enter a number between 1-5.")
                input("Press Enter to continue...")

        except KeyboardInterrupt:
            clear_screen()
            print("\n\n👋 Program interrupted. Goodbye!\n")
            break
        except Exception as exc:
            print(f"\n❌ An error occurred: {exc}")
            input("Press Enter to continue...")


if __name__ == "__main__":#
    main()
