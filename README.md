import java.time.LocalDate;

public abstract class Vehicle {
    protected String regNo;
    protected String type;
    protected double odometer;
    protected String status;
    protected LocalDate lastServiceDate;

    public Vehicle(String regNo, String type, double odometer, String status, LocalDate lastServiceDate) {
        this.regNo = regNo;
        this.type = type;
        this.odometer = odometer;
        this.status = status;
        this.lastServiceDate = lastServiceDate;
    }

    // Encapsulation
    public double getOdometer() {
        return odometer;
    }

    public void updateOdometer(double newOdometer) {
        if (newOdometer > this.odometer) {
            this.odometer = newOdometer;
        }
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }

    public String getRegNo() {
        return regNo;
    }

    public LocalDate getLastServiceDate() {
        return lastServiceDate;
    }

    public void setLastServiceDate(LocalDate date) {
        this.lastServiceDate = date;
    }

    public abstract LocalDate nextServiceDue();

    public abstract double operatingCostPerKm();

    public double utilization() {
        return odometer / 1000; // basic example: utilization in km per 1000 units
    }
}
import java.time.LocalDate;

public class Car extends Vehicle {
    public Car(String regNo, double odometer, String status, LocalDate lastServiceDate) {
        super(regNo, "Car", odometer, status, lastServiceDate);
    }

    @Override
    public LocalDate nextServiceDue() {
        return lastServiceDate.plusMonths(6);
    }

    @Override
    public double operatingCostPerKm() {
        return 0.10; // hypothetical
    }
}
import java.time.LocalDate;

public class ServiceRecord {
    private static int counter = 1;
    private int recordId;
    private Vehicle vehicle;
    private String serviceType;
    private double cost;
    
private LocalDate date;
    private String notes;

    public ServiceRecord(Vehicle vehicle, String serviceType, double cost, LocalDate date, String notes) {
        this.recordId = counter++;
        this.vehicle = vehicle;
        this.serviceType = serviceType;
        this.cost = cost;
        this.date = date;
        this.notes = notes;
    }

    public double getCost() {
        return cost;
    }

    public Vehicle getVehicle() {
        return vehicle;
    }

    public LocalDate getDate() {
        return date;
    }

    public String toString() {
        return "ServiceRecord{" + recordId + ", " + vehicle.getRegNo() + ", " + serviceType + ", " + cost + ", " + date + "}";
    }
}
public class FuelEntry {
    private static int entryCounter = 1;
   
 private int entryId;
    private Vehicle vehicle;
    private double liters;
    private double pricePerLiter;
    private double odometer;
    private String station;

    public FuelEntry(Vehicle vehicle, double liters, double pricePerLiter, double odometer, String station) {
        this.entryId = entryCounter++;
        this.vehicle = vehicle;
        this.liters = liters;
        this.pricePerLiter = pricePerLiter;
        this.odometer = odometer;
        this.station = station;
    }

    public FuelEntry(Vehicle vehicle, double totalAmount, double odometer, String station) {
        this(vehicle, totalAmount / 1.5, 1.5, odometer, station); // Overloaded method
    }

    public double getTotalCost() {
        return liters * pricePerLiter;
    }

    public Vehicle getVehicle() {
        return vehicle;
    }

    public String toString() {
       

 return "FuelEntry{" + entryId + ", " + vehicle.getRegNo() + ", liters=" + liters + ", total=" + getTotalCost() + "}";
    }
}

import java.time.LocalDate;
import java.util.*;

public class FleetService {
    private List<Vehicle> vehicles = new ArrayList<>();
    private List<ServiceRecord> services = new ArrayList<>();
    private List<FuelEntry> fuels = new ArrayList<>();

    public void registerVehicle(Vehicle v) {
        vehicles.add(v);
    }

    public void addService(ServiceRecord s) {
        services.add(s);
        s.getVehicle().setLastServiceDate(s.getDate());
    }

    public void logFuel(FuelEntry f) {
        fuels.add(f);
        f.getVehicle().updateOdometer(f.odometer);
    }

    public List<Vehicle> getVehiclesDueForService() {
        List<Vehicle> dueList = new ArrayList<>();
        for (Vehicle v : vehicles) {
            if (LocalDate.now().isAfter(v.nextServiceDue())) {
                dueList.add(v);
            }
        }
        return dueList;
    }

    public double getMonthlyFuelCost(int month, int year) {
        return fuels.stream()
                .filter(f -> f.getVehicle() != null &&
                        f.getVehicle().getLastServiceDate().getMonthValue() == month &&
                        f.getVehicle().getLastServiceDate().getYear() == year)
                .mapToDouble(FuelEntry::getTotalCost)
                .sum();
    }

    public void printUtilizationReport() {
        for (Vehicle v : vehicles) {
            System.out.println(v.getRegNo() + " → Utilization: " + v.utilization());
        }
    }

    public void printServiceAlerts() {
        List<Vehicle> due = getVehiclesDueForService();
        System.out.println("Service Due Vehicles:");
        for (Vehicle v : due) {
            System.out.println(v.getRegNo() + " → Due: " + v.nextServiceDue());
        }
    }

    public void printFuelExpenses() {
        double total = fuels.stream().mapToDouble(FuelEntry::getTotalCost).sum();
        System.out.println("Total Fuel Expenses: " + total);
    
}
}
import java.time.LocalDate;

public class FleetAppMain {
    public static void main(String[] args) {
        FleetService service = new FleetService();

        Vehicle car1 = new Car("CAR123", 5000, "active", LocalDate.of(2025, 1, 1));
        Vehicle bike1 = new Bike("BIKE456", 2000, "active", LocalDate.of(2024, 12, 1));
        Vehicle truck1 = new Truck("TRUCK789", 10000, "inactive", LocalDate.of(2025, 3, 15));

        service.registerVehicle(car1);
        service.registerVehicle(bike1);
        service.registerVehicle(truck1);

        service.logFuel(new FuelEntry(car1, 40, 1.5, 5100, "Shell"));
        service.logFuel(new FuelEntry(car1, 60.0, 1.5, 5200, "BP")); // Overloaded
        service.logFuel(new FuelEntry(bike1, 10, 1.3, 2050, "HP"));

        service.addService(new ServiceRecord(car1, "Oil Change", 150.0, LocalDate.of(2025, 9, 1), "Routine"));
        service.addService(new ServiceRecord(truck1, "Brake Check", 300.0, LocalDate.of(2025, 8, 20), "Urgent"));

        System.out.println("\n--- Service Alerts ---");
        service.serviceDueAlerts();

        System.out.println("\n--- Fuel Report ---");
        service.printFuelExpenseReport();

        System.out.println("\n--- Utilization ---");
        service.computeUtilization();

        System.out.println("\n--- Polymorphic Cost per KM ---");
        for (Vehicle v : new Vehicle[]{car1, bike1, truck1}) {
            System.out.println(v.getRegNo() + " cost/km: " + v.operatingCostPerKm());
        }
    }
}# pradeep
javaprogramming
