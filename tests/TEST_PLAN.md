def parse_time(time_text):
    """Convert a time in HH:MM format to minutes since midnight."""
    parts = time_text.split(":")

    if len(parts) != 2:
        raise ValueError("Time must have HH:MM format.")

    hour_text, minute_text = parts

    if not hour_text.isdigit() or not minute_text.isdigit():
        raise ValueError("Hour and minute must be numeric.")

    hour = int(hour_text)
    minute = int(minute_text)

    if hour < 0 or hour > 23:
        raise ValueError("Hour must be between 0 and 23.")

    if minute < 0 or minute > 59:
        raise ValueError("Minute must be between 0 and 59.")

    return hour * 60 + minute