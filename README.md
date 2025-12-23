# STUDENT-GRADE-CALCULATOR
import java.util.*;
class Grade
{
	public static void main(String args[])
	{
	  Scanner sc=new Scanner(System.in);
	  int totalmarks=0;
	  System.out.print("number of subjects is =");
      int sub=sc.nextInt();
      for(int i=1;i<=sub;i++)
      {
      	System.out.println("Enter the marks obtain ");
      	int marks =sc.nextInt();
      	totalmarks=totalmarks+marks;
      }
      double per=totalmarks/sub;
      String grade;
      if(per>=90)
      {
      	grade="A+";
      }
      else if(per>=80)
      {
      	grade="A";
      }
      else if(per>=70)
      {
      	grade="B+";
      }
      else if(per>=60)
      {
      	grade="B";
      }
      else if(per>=50)
      {
      	grade="C+";
      }
      else if(per>=35)
      {
      	grade="C";
      }
      else 
      {
      	grade="F";
      }
      System.out.println("#RESULT#");
      System.out.println("Totalmarks="+totalmarks);
      System.out.println("Percentage="+per+"%");
      System.out.println("Gread="+grade);
  

	}
}
