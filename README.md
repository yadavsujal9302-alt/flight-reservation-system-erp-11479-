// Flight Reservation System Simulator - Single File
class Passenger {
    private String name;
    private int id;

    public Passenger(String name, int id) {
        this.name = name;
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public int getId() {
        return id;
    }
}

class Flight {
    private final int MAX_SEATS;
    private Passenger[] seats;

    public Flight(int totalSeats) {
        this.MAX_SEATS = totalSeats;
        this.seats = new Passenger[MAX_SEATS];
        System.out.println("Flight Created with " + MAX_SEATS + " seats.");
    }

    public boolean bookSeat(Passenger p) {
        // Prevent duplicate booking
        for (Passenger seat : seats) {
            if (seat!= null && seat.getId() == p.getId()) {
                System.out.println("Passenger " + p.getName() + " already booked.");
                return false;
            }
        }

        // Check availability and assign
        for (int i = 0; i < MAX_SEATS; i++) {
            if (seats[i] == null) {
                seats[i] = p;
                System.out.println("Passenger " + p.getName() + " booked successfully.");
                return true;
            }
        }

        // If all seats filled
        System.out.println("Flight Full! Booking failed for Passenger: " + p.getName());
        return false;
    }

    public void displaySeatStatus() {
        System.out.println("\nSeat Status:");
        for (int i = 0; i < MAX_SEATS; i++) {
            if (seats[i] == null) {
                System.out.println("Seat " + (i + 1) + ": Empty");
            } else {
                System.out.println("Seat " + (i + 1) + ": " + seats[i].getName());
            }
        }
        System.out.println();
    }
}

public class Main {
    public static void main(String[] args) {
        Flight flight = new Flight(5);

        Passenger p1 = new Passenger("Aman", 101);
        Passenger p2 = new Passenger("Rahul", 102);
        Passenger p3 = new Passenger("Riya", 103);

        flight.bookSeat(p1);
        flight.bookSeat(p2);

        flight.displaySeatStatus();

        flight.bookSeat(new Passenger("Simran", 104));
        flight.bookSeat(new Passenger("Karan", 105));
        flight.bookSeat(new Passenger("Neha", 106));
        flight.bookSeat(p3);
    }
}# flight-reservation-system-erp-11479-
my practical on flight reservation system
