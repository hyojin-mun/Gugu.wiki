Welcome to the Gugu wiki!

> ### 구구위키에 오신 것을 환영 ~~~ !!

***
1. 변수 하나 반복문
```
public class gugu {
	public static void main(String[] args) {
                for(int n =1;n<10;n++) {
			System.out.println("2*"+n+"="+2*n);
		}
        }
}
```

***

2. 변수 세개 반복문
```
public class gugu {
	public static void main(String[] args) {
		
		int result = 0; 
		int i,j =0;	//변수 선언 및 초기화
	  
		for (i=1;i<10;i++) { 
			for(j=1;j<10;j++) { 
				result=i*j;
				System.out.print( i+"*"+j+"="+result+"    "); 
			}System.out.println();
		}System.out.print( i+"*"+j+"="+result+"    ");
        }
}
```

***

3. 스캐너 사용
```
import java.util.Scanner;

public class gugu {
	public static void main(String[] args) {
                Scanner scanner =new Scanner(System.in);
		System.out.println("숫자를 입력해 ! :");
		int n= scanner.nextInt();
		for(int m=1;m<10;m++) {
		System.out.println(n+"*"+m+"="+n*m);
		}
        }
}
```

***

4. 스캐너, If문 사용
```
import java.util.Scanner;

public class gugu {
	public static void main(String[] args) {
                Scanner scanner = new Scanner(System.in);
		System.out.println("숫자 입력 : ");
		int n = scanner.nextInt();
		if (n<2 || n>9) {
			System.out.println("지대로 입력하샘");
		}else {
		for(int i=1;i<10;i++) {
			System.out.println(n+"*"+i+"="+n*i);
		}
		}	
	}
}
```

***

5. 배열 사용
```
public class gugu {
	public static void main(String[] args) {
		
		int[] result = new int[9];	//배열 생성_숫자 9개를 가지는 배열	
		for(int n=1;n<10;n++) {
			for(int i=0;i<result.length;i++) {	//배열은 0부터 시작이다 
				result[i]=n*(i+1);	//배열에 값 넣기
				System.out.print(n+"*"+(i+1)+"="+result[i]+"	");
			}System.out.println();
		}
	}
}
```

***

6. 메소드 사용
```
public class gugu {
	
	public static int[] cal(int n) {
		int result[]= new int[9];	//배열 생성
		for(int i=0;i<result.length;i++) {	//배열의 시작은 0
			result[i]=n*(i+1);	//배열에 값 저장
		}
		return result;
	}
	public static void print(int[] result, int n) {
		
		for(int i=0;i<result.length;i++) {
			System.out.println(n+"*"+(i+1)+"="+result[i]+"	");
		}
	}
	public static void main(String[] args) {
		
//		int[] result=cal(2);
//		print(result);
//		
//		result=cal(3);
//		print(result);
//		
//		result=cal(4);
//		print(result);
		
		for(int i=1;i<10;i++) {
			int[] result=cal(i);
			print(result, i);
			
		}
	}
}
```

***

7. 클래스 사용
* gugu.java
```
public class gugu {
		public static int[] cal(int n) {
		int result[]= new int[9];	//배열 생성
		for(int i=0;i<result.length;i++) {	//배열의 시작은 0
			result[i]=n*(i+1);	//배열에 값 저장
		}
		return result;
		}
	public static void print(int[] result, int n) {
		
		for(int i=0;i<result.length;i++) {
			System.out.println(n+"*"+(i+1)+"="+result[i]+"	");
		}
	}
}
```
* guguMain.java
```

public class guguMain {
	public static void main(String[] args) {
		
		for(int i=1;i<10;i++) {
			int[] result=gugu.cal(i);
			gugu.print(result, i);
			
		}
	}
}
```

***

8. 미션
```
import java.util.Scanner;

public class guguMission {
	public static void main(String[] args) {
		Scanner scanner=new Scanner(System.in);
		System.out.print("숫자를 입력하라 (i,j) : ");
		String inputValue =scanner.nextLine();
		String[] splitedValue = inputValue.split(",");
		
		int i=Integer.parseInt(splitedValue[0]);
		int j=Integer.parseInt(splitedValue[1]);
		for(int n=1;n<i+1;n++) {
			for(int m=1;m<j+1;m++) {
				System.out.print(n+"*"+m+"="+n*m+"	");
			}System.out.println();
		}
	}
}
```
![](C:\Users\C556\Desktop\guguMission.PNG)