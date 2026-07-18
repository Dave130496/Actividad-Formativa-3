import java.util.Scanner;

/**
 * Main.java
 * Programa de ejemplo que demuestra herencia en Java.
 * - Clase base: Producto
 * - Subclases: ProductoElectronico, ProductoTextil
 * - Se reutilizan atributos y métodos de la clase base.
 * - Se sobrescribe calcularTotal() cuando es necesario.
 *
 */

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Entrada de datos
        System.out.println("Ingresa el precio del producto a importar:");
        double precio = sc.nextDouble();

        // Instanciacion de la clase base Producto
        Producto productoBase = new Producto(precio);
        System.out.println("\n--- Producto base ---");
        System.out.println("Precio base: $" + productoBase.getPrecio());
        System.out.println("Total calculado: $" + productoBase.calcularTotal());

        // Instanciacion de una subclase: ProductoElectronico
        // Atributo adicional: garantiaEnMeses
        ProductoElectronico telefono = new ProductoElectronico(precio, "China", 24);
        System.out.println("\n--- Producto electronico ---");
        System.out.println("Precio base: $" + telefono.getPrecio());
        System.out.println("Pais de origen: " + telefono.getPaisOrigen());
        System.out.println("Garantia (meses): " + telefono.getGarantiaEnMeses());
        // Llamada a método heredado y sobrescrito
        System.out.println("Total calculado (electronico): $" + telefono.calcularTotal());
        // Metodo exclusivo de la subclase
        telefono.mostrarInformacionTecnica();

        // Instanciación de otra subclase: ProductoTextil
        // Atributo adicional: material
        ProductoTextil camiseta = new ProductoTextil(precio, "India", "Algodon");
        System.out.println("\n--- Producto textil ---");
        System.out.println("Precio base: $" + camiseta.getPrecio());
        System.out.println("Material: " + camiseta.getMaterial());
        System.out.println("Total calculado (textil): $" + camiseta.calcularTotal());
        camiseta.mostrarEtiqueta();

        sc.close();
    }
}

/**
 * Clase base Producto
 * - Define el atributo precio
 * - Provee constructor y método calcularTotal()
 * - Otros métodos de acceso (getters)
 */
class Producto {
    // Atributo protegido para permitir acceso en subclases si es necesario
    protected double precio;

    // Constructor de la clase base
    public Producto(double precio) {
        this.precio = precio;
    }

    // Getter para precio
    public double getPrecio() {
        return precio;
    }

    /**
     * Metodo para calcular el total con incremento.
     * Este método puede ser reutilizado por las subclases.
          */
    public double calcularTotal() {
        if (precio < 1500) {
            return precio * 1.11;
        } else {
            return precio * 1.08;
        }
    }
}

/**
 * Subclase ProductoElectronico
 * - Hereda de Producto
 * - Añade atributos propios: paisOrigen, garantiaEnMeses
 * - Sobrescribe calcularTotal() para aplicar un impuesto adicional
 * - Añade método exclusivo mostrarInformacionTecnica()
 */
class ProductoElectronico extends Producto {
    private String paisOrigen;
    private int garantiaEnMeses;

    // Constructor de la subclase que llama al constructor de la clase base con super()
    public ProductoElectronico(double precio, String paisOrigen, int garantiaEnMeses) {
        super(precio); 
        this.paisOrigen = paisOrigen;
        this.garantiaEnMeses = garantiaEnMeses;
    }

    public String getPaisOrigen() {
        return paisOrigen;
    }

    public int getGarantiaEnMeses() {
        return garantiaEnMeses;
    }

    /**
     * Sobrescritura del metodo calcularTotal()
     * - Reutiliza la logica de la clase base llamando a super.calcularTotal()
     * - Añade un impuesto especial para electrónicos (ejemplo: 2% adicional)
     */
    @Override
    public double calcularTotal() {
        double totalBase = super.calcularTotal(); // reutiliza el metodo de la clase base
        double impuestoElectronico = totalBase * 0.02; // 2% adicional
        return roundTwoDecimals(totalBase + impuestoElectronico);
    }

    // Metodo exclusivo de ProductoElectronico
    public void mostrarInformacionTecnica() {
        System.out.println("." + "Informacion tecnica: Este producto electronico incluye garantia de " 
                + garantiaEnMeses + " meses. Origen: " + paisOrigen);
    }

    // Utilidad para redondear a dos decimales
    private double roundTwoDecimals(double value) {
        return Math.round(value * 100.0) / 100.0;
    }
}

/**
 * Subclase ProductoTextil
 * - Hereda de Producto
 * - Añade atributo material
 * - Puede usar el cálculo base, pero aplica un descuento si el material es algodon
 * - Añade metodo exclusivo mostrarEtiqueta()
 */
class ProductoTextil extends Producto {
    private String paisOrigen;
    private String material;

    public ProductoTextil(double precio, String paisOrigen, String material) {
        super(precio);
        this.paisOrigen = paisOrigen;
        this.material = material;
    }

    public String getPaisOrigen() {
        return paisOrigen;
    }

    public String getMaterial() {
        return material;
    }

    /**
     * Sobrescritura opcional: si el material es "Algodón", aplicamos un descuento del 5%
     * después de calcular el total base (reutilizamos super.calcularTotal()).
     */
    @Override
    public double calcularTotal() {
        double totalBase = super.calcularTotal();
        if (material != null && material.equalsIgnoreCase("Algodon")) {
            double descuento = totalBase * 0.05; // 5% de descuento
            return roundTwoDecimals(totalBase - descuento);
        } else {
            return roundTwoDecimals(totalBase);
        }
    }

    // Método exclusivo de ProductoTextil
    public void mostrarEtiqueta() {
        System.out.println("Etiqueta: Producto textil de " + material + ". Origen: " + paisOrigen + ".");
    }

    private double roundTwoDecimals(double value) {
        return Math.round(value * 100.0) / 100.0;
    }
}

