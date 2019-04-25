## App.java

```java
package com.ucpbased.ucp;

import com.ucp.mainInterface.UseCasePoints;
import com.ucp.riskFactors.ProductivityFactors;

/**
 * @author Zhamri Che Ani
 * <p>
 * Use Case Points (UCP)
 * This class is a test driver to demonstrate the implementation of UCP.
 */
public class App {

    private static UseCasePoints useCasePoints;
    private static ProductivityFactors productivityFactors;

    private static double UUCP;
    private static double TCF;
    private static double ECF;
    private static double UCP;
    private static double MH;

    public static void main(String[] args) {
        computeUseCasePoints();
        computeProductivityFactors();
        printResult();
    }

    /**
     * Step 8: Compute Use Case Points (UCP)
     */
    public static void computeUseCasePoints() {
        useCasePoints = new UseCasePoints();
        useCasePoints.setModel("UCP");
        useCasePoints.setAssessmentUAW(0, 0, 5);
        useCasePoints.setAssessmentUUCW(0, 29, 0);
        useCasePoints.setAssessmentTCF(3, 3, 3, 3, 0, 3, 3, 0, 3, 3, 3, 0, 3);
        useCasePoints.setAssessmentECF(3, 3, 3, 3, 3, 3, 0, 0);
        UUCP = useCasePoints.computeUUCP();
        TCF = useCasePoints.computeTCF();
        ECF = useCasePoints.computeECF();
        UCP = useCasePoints.calculateUCP(UUCP, TCF, ECF);
    }

    /**
     * Step 9: Compute estimated number of man-hours (effort)
     */
    public static void computeProductivityFactors() {
        productivityFactors = new ProductivityFactors(UCP, 28);
        MH = productivityFactors.calculateMH();
        System.out.println(MH);
    }

    /**
     * To print the result
     */
    private static void printResult() {
        System.out.println("==================");
        System.out.println("UCP");
        System.out.println("==================");
        System.out.println("UUCP: " + UUCP);
        System.out.println("TCF: " + TCF);
        System.out.println("ECF: " + ECF);
        System.out.println("UCP: " + UCP);
        System.out.println("MH: " + MH);
    }
}

```