# Features

This document outlines the current features and functionality of the Effective Office project, with a focus on the
Meeting Room Tablet Application.

## Meeting Room Tablet Application

The Meeting Room Tablet Application is the primary client interface for the Effective Office system, designed to be
mounted outside meeting rooms for easy booking and management.

<img src="../media/tablet/demo-tablet.gif" style="height: 50%;" />

### Core Features

| Feature                     | Description                                           |
|-----------------------------|-------------------------------------------------------|
| Real-time Availability      | Displays up-to-date status of meeting rooms           |
| Quick Booking               | Instantly reserve an available room with a single tap |
| Time-Specific Reservations  | Book rooms for specific time slots                    |
| Booking Cancellation        | Cancel existing reservations with ease                |
| Early Room Release          | Free up the room before the end of the reservation    |
| Google Calendar Integration | Syncs all bookings with Google Calendar               |

### Feature Details

#### Real-time Availability

- **Current Status Display**: Shows whether a room is available or occupied
- **Upcoming Bookings**: Displays the next scheduled meetings for the room
- **Visual Indicators**: Color-coded status (green for available, red for occupied)
- **Time Remaining**: Shows how much time is left in the current booking

#### Quick Booking

- **One-Tap Booking**: Reserve the room immediately with a single tap
- **Default Duration**: Configurable default booking duration
- **User Identification**: Optional user authentication for booking tracking
- **Confirmation**: Visual and optional sound confirmation of successful booking

#### Time-Specific Reservations

- **Time Slot Selection**: Choose specific start and end times for bookings
- **Date Selection**: Book rooms for future dates
- **Duration Controls**: Easily adjust the duration of the booking
- **Availability Check**: Prevents double-booking by checking availability

#### Booking Cancellation

- **Cancel Own Bookings**: Users can cancel their own reservations
- **Admin Cancellation**: Administrators can cancel any booking
- **Cancellation Reason**: Optional field to provide a reason for cancellation
- **Notification**: Optional notification to affected users

#### Early Room Release

- **Release Button**: Easily release a room when a meeting ends early
- **Partial Release**: Option to release only part of the booked time
- **Availability Update**: Immediate update of room status to available
- **Calendar Sync**: Updates the calendar event to reflect the early release

#### Google Calendar Integration

- **Two-way Synchronization**: Changes in the app reflect in Google Calendar and vice versa
- **Calendar Selection**: Choose which calendar to sync with
- **Event Details**: Comprehensive meeting details in calendar events
- **Attendee Management**: Support for adding attendees to calendar events

## Backend Features

### Room Management

- **Room Configuration**: Set room capacity, equipment, and other properties
- **Room Grouping**: Organize rooms by location or department
- **Room Status Tracking**: Monitor room usage and availability

### Booking Management

- **Booking Rules**: Configurable rules for booking duration, advance notice, etc.
- **Recurring Bookings**: Support for recurring meeting schedules
- **Booking Approval**: Optional approval workflow for bookings
- **Conflict Resolution**: Tools for resolving booking conflicts

## Feature Roadmap

For information about upcoming features and development priorities, please see the [Roadmap](./Roadmap.md) page.