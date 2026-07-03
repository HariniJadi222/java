public class Conditionalstmt {
    public static void main(String args[]){
        int x=7;
        int y= 15;
        int z=9;
        if (x<y && x>z) 
            System.out.println(x);
        else if(y>x &&y>z)
            System.out.println(y);
        else
            System.out.println(z);
    }
}
output:
15

public class Conditionalstmt{
public static void main(String args[]){
int n=4;
int result=0;
if(n%2==0)
result=10;
else
result=20;
System.out.println(result);
}
}
output: 
10

class Conditionalstmt{
public static void main(String args[]){
int n=5;
int result=0;
result=n%2==0?10:20;
System.out.print(result)
}
}
output:
20

public class Conditionalstmt {
    public static void main(String args[]){
        int n=3;
        switch (n) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            case 4:
                System.out.println("Thursday");
                break;
            case 5:
                System.out.println("Friday");
                break;
            case 6:
                System.out.println("Saturday");
                break;
            case 7:
                System.out.println("Sunday");
        
            default:
                System.out.println("nothing ");
                break;
        }
    }
}
output:
Wednesday

public class Conditionalstmt{
public static void main(String[] args){
String day= "Monday";
switch(day){
case Sunday -> System.out.println("9am");
case Monday -> System.out.println("6am");
case Tuesday -> System.out.println("7am");
case Friday -> System.out.println("8am");
default -> System.out.println("11am");
}
}
}

output:
6am

public class Conditionalstmt {
    public static void main(String[] args){
        String day="Saturday";
        String result="";
        switch (day) {
            case "Monday"-> result ="7am"; 
            case "Tuesday"-> result="6am";   
            case "Sunday" -> result="9am";
            case "Saturday" ->result ="8am";
            default -> result="11am";
        }
        System.out.println(result);
    }
}
output:
8am

public class Conditionalstmt {
    public static void main(String[] args){
        String day="Sunday";
        String result="";
        result= switch (day) {
            case "Monday"-> "7am"; 
            case "Tuesday"-> "6am";   
            case "Sunday" -> "9am";
            case "Saturday" ->"8am";
            default -> "11am";
        };
        System.out.println(result);
    }
}
output:
9am

public class Conditionalstmt {
    public static void main(String[] args){
        String day="Friday";
        String result="";
        result= switch (day) {
            case "Monday": yield "7am"; 
            case "Tuesday": yield "6am";   
            case "Sunday" : yield "9am";
            case "Saturday" : yield"8am";
            default : yield "11am";
        };
        System.out.println(result);
    }
}
output:
11am
