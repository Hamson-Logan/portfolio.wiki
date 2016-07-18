
Junit testing is a great way to test programs for problems as you develop the program. one strategy is to create some junit tests from the beginning so that as you create the program it is working the way you designed it to. 


`import static org.junit.Assert.*;

import org.junit.AfterClass;
import org.junit.BeforeClass;
import org.junit.Test;

public class ExampleTest {

	public static Loan loan;

	public double delta = 0.005;

	@BeforeClass

	public static void setUP(){

		loan = new Loan(2.5, 30, 100000.00);

	}

//here we test the upper end of the posible loan.

	@Test

	public void testLoanAMount() {

		assertEquals(100000.00, loan.getLoanAmount(), delta);

	}

//here we test the lower end of posible loan.

	@Test

	public void testMonthlyPayment() {

		assertEquals(395.12, loan.getMonthlyPayment(), delta);

	}

//Here we test an out of bound loan to make sure it is out of bound.

	@Test

	public void testTotalPayment() {

		assertEquals(142243.52, loan.getTotalPayment(), delta);

	}
		
	



@AfterClass

public static void tearDown(){

	loan = null;

}

}`