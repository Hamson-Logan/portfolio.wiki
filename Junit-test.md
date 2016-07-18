`import static org.junit.Assert.*;

import org.junit.AfterClass;
import org.junit.BeforeClass;
import org.junit.Test;

public class LoanTest {
	public static Loan loan;
	public double delta = 0.005;
	@BeforeClass
	public static void setUP(){
		loan = new Loan(2.5, 30, 100000.00);
	}
	@Test
	public void testLoanAMount() {
		assertEquals(100000.00, loan.getLoanAmount(), delta);
	}
	@Test
	public void testMonthlyPayment() {
		assertEquals(395.12, loan.getMonthlyPayment(), delta);
	}
	@Test
	public void testTotalPayment() {
		assertEquals(142243.52, loan.getTotalPayment(), delta);
	}
		
	



@AfterClass
public static void tearDown(){
	loan = null;
}
}`