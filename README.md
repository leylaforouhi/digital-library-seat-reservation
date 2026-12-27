import json
from pathlib import Path
from datetime import datetime, timedelta

DATA_FILE = Path("seat_reservations.json")
TOTAL_SEATS = 20


def load_data():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load reservation data.")
        return []


def save_data(reservations):
    DATA_FILE.write_text(
        json.dumps(reservations, indent=4),
        encoding="utf-8"
    )


def next_id(reservations):
    return max(
        (item.get("id", 0) for item in reservations),
        default=0
    ) + 1


def get_datetime(value):
    return datetime.strptime(value, "%Y-%m-%d %H:%M")


def reserve_seat(reservations):
    name = input("Your name: ").strip()
    if not name:
        print("Name cannot be empty.")
        return

    try:
        seat = int(input(f"Seat number (1-{TOTAL_SEATS}): "))
        if not 1 <= seat <= TOTAL_SEATS:
            raise ValueError

        start = get_datetime(
            input("Start time (YYYY-MM-DD HH:MM): ").strip()
        )
        end = get_datetime(
            input("End time (YYYY-MM-DD HH:MM): ").strip()
        )

        if start <= datetime.now():
            print("Reservation must start in the future.")
            return

        if end <= start:
            print("End time must be after start time.")
            return

    except ValueError:
        print("Invalid seat number or date format.")
        return

    for item in reservations:
        if item.get("seat") != seat:
            continue

        if item.get("status") != "Active":
            continue

        try:
            old_start = get_datetime(item["start"])
            old_end = get_datetime(item["end"])
        except (ValueError, KeyError, TypeError):
            continue

        if start < old_end and end > old_start:
            print("This seat is already reserved during that period.")
            return

    reservation = {
        "id": next_id(reservations),
        "name": name,
        "seat": seat,
        "start": start.strftime("%Y-%m-%d %H:%M"),
        "end": end.strftime("%Y-%m-%d %H:%M"),
        "status": "Active"
    }

    reservations.append(reservation)
    save_data(reservations)
    print(f"Seat {seat} reserved successfully.")


def list_reservations(reservations):
    if not reservations:
        print("No reservations found.")
        return

    for item in reservations:
        print(
            f"\nID: {item.get('id')}"
            f"\nName: {item.get('name')}"
            f"\nSeat: {item.get('seat')}"
            f"\nStart: {item.get('start')}"
            f"\nEnd: {item.get('end')}"
            f"\nStatus: {item.get('status')}"
        )


def show_availability(reservations):
    try:
        start = get_datetime(
            input("Start time (YYYY-MM-DD HH:MM): ").strip()
        )
        end = get_datetime(
            input("End time (YYYY-MM-DD HH:MM): ").strip()
        )

        if end <= start:
            print("End time must be after start time.")
            return

    except ValueError:
        print("Invalid date format.")
        return

    occupied = set()

    for item in reservations:
        if item.get("status") != "Active":
            continue

        try:
            old_start = get_datetime(item["start"])
            old_end = get_datetime(item["end"])
            seat = int(item["seat"])
        except (ValueError, KeyError, TypeError):
            continue

        if start < old_end and end > old_start:
            occupied.add(seat)

    available = [
        seat for seat in range(1, TOTAL_SEATS + 1)
        if seat not in occupied
    ]

    print("\nAvailable seats:")
    print(", ".join(map(str, available)) if available else "No seats available.")


def cancel_reservation(reservations):
    try:
        reservation_id = int(input("Reservation ID: "))
    except ValueError:
        print("Enter a valid ID.")
        return

    reservation = next(
        (item for item in reservations if item.get("id") == reservation_id),
        None
    )

    if reservation is None:
        print("Reservation not found.")
        return

    if reservation.get("status") != "Active":
        print("This reservation is not active.")
        return

    reservation["status"] = "Cancelled"
    save_data(reservations)
    print("Reservation cancelled successfully.")


def show_summary(reservations):
    active = sum(
        item.get("status") == "Active"
        for item in reservations
    )
    cancelled = sum(
        item.get("status") == "Cancelled"
        for item in reservations
    )

    print("\n=== Reservation Summary ===")
    print(f"Total reservations: {len(reservations)}")
    print(f"Active reservations: {active}")
    print(f"Cancelled reservations: {cancelled}")
    print(f"Total seats: {TOTAL_SEATS}")


def main():
    reservations = load_data()

    while True:
        print("\n=== Digital Library Seat Reservation ===")
        print("1. Reserve a seat")
        print("2. View reservations")
        print("3. Check seat availability")
        print("4. Cancel reservation")
        print("5. View summary")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            reserve_seat(reservations)
        elif choice == "2":
            list_reservations(reservations)
        elif choice == "3":
            show_availability(reservations)
        elif choice == "4":
            cancel_reservation(reservations)
        elif choice == "5":
            show_summary(reservations)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
