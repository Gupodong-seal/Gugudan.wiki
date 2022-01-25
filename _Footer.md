## 단축키 이용해보기
* 단축키를 이용하면 보다 빠르고 덜 귀찮게 코드를 복사하거나 변경 가능합니다.
```

public class Gugudan { 
	public static void main(String[] args) {
		// 2단
		
		System.out.println("2단");
		System.out.println(2 * 1);
		System.out.println(2 * 2);
		System.out.println(2 * 3);
		System.out.println(2 * 4);
		System.out.println(2 * 5);
		System.out.println(2 * 6);
		System.out.println(2 * 7);
		System.out.println(2 * 8);
		System.out.println(2 * 9);

		// 3단
		System.out.println("3단");
		System.out.println(3 * 1);
		System.out.println(3 * 2);
		System.out.println(3 * 3);
		System.out.println(3 * 4);
		System.out.println(3 * 5);
		System.out.println(3 * 6);
		System.out.println(3 * 7);
		System.out.println(3 * 8);
		System.out.println(3 * 9);
		
		
	}
}
```

2,3단을 적으면서 영타연습과 단축키
ctrl + Alt + 위/아래 방향키(한줄복사), Alt + 위/아래 방향키(한줄코드 이동)을 배웠습니다.


## 입력과, 변수

* 입력하여 구구단 단수를 정하는것과 변수에 대해 배우기
```
1) import java.util.Scanner;
2) Scanner scanner = new Scanner(System.in);
   int number = scanner.nextInt();
3)	        System.out.println(number * 1);
	        System.out.println(number * 2);
	        System.out.println(number * 3);
	        System.out.println(number * 4);
	        System.out.println(number * 5);
	        System.out.println(number * 6);
	        System.out.println(number * 7);
	        System.out.println(number * 8);
	        System.out.println(number * 9);
```


1) 같은 경우는 import java라는 함수를 통해 유틸리티 스캐너를 불러올수 있습니다. 라이브러리?인거 같습니다.
2) "1)"에서 불러왔기때문에 "2)" 코드를 쓸 수 있는것입니다. new는 인스턴스라는 개념인데 뒤쪽에서 다시 다룰것같습니다.
int 라는 변수를 사용해봤고 char, double, string 등 다른 변수들이 존재한다는 것을 배웠습니다.
3) "3)"을 통해 1에서 9단 중 선택하여 입력하면 입력된 단수의 1에서 9까지 곱셈값이 나타나게 됩니다.

## 조건문, 반복문

```
	System.out.println("구구단 중 출력할 단은? : ");
		Scanner scanner = new Scanner(System.in);
        int number = scanner.nextInt();
        System.out.println("사용자가 입력한 값 : " + number);
        
        if(number < 2) {
        	System.out.println(" 값을 잘못 입력했습니다.");
        }
        else if(number > 9) {
        	System.out.println(" 값을 잘못 입력했습니다.");
        }
        else {
        
        for(int i = 1; i < 10; i++) {
        	System.out.println(number * i);
        }
        }
```

반복문 while, for문을 이용해보았고 조건문if를 이용하여 2~9단만 출력하고 이외의 숫자는 "값을 잘못 입력했습니다"라고 출력합니다.

## 배열을 활용해 구구단, 이중 for문

```
		int[] result = new int[9];
		for(int i=0; i <= result.length; i++) {
			result[i] =  2  * (i + 1);      // 계산 결과를 배열에 저장   
		}
	
		for(int i=0; i <result.length; i++) {
			System.out.println(result[i]);  // 계산 결과를 화면에 출력
```
배열을 활용해 2단을 구현한 것입니다.

* 추가 문제 요구사항 (이중 폴문을 통해 2~9단 구구단 구현)
```
			int[] result = new int[9];
				for(int j = 2; j < 10; j++) {
					System.out.println(j+"단");
1)				for(int i=0; i < result.length; i++) {
						result[i] = j * (i + 1);
					}
					for(int i=0; i <result.length; i++) {
						System.out.println(result[i]);
```
처음에 이중for문 코딩 후에 이게 왜 안되지? 하면서 검색 후 정답과 비교해보았더니
"1)"  for(int i=0; i < result.length; i++) { 이어야하는데 for(int i=0; i <= result.length; i++) {
으로 조건식에 "i <="으로 입력한게 화근이었습니다. 부등호를 고치고 정상 출력되는 것을 확인했습니다.

## 메소드를 이용해 복잡한 코드 간단하게 만들기
```

public class Gugudan { 
	public static int[] calculate(int times) {
		int[] result = new int[9];
		for(int i=0; i < result.length; i++) {
			result[i] =  times  * (i + 1);
		}
		return result;
	}

	public static void print(int[] result) {
		for(int i=0; i <result.length; i++) {
			System.out.println(result[i]);
	}
}
	public static void main(String[] args) {
		for(int i =2; i < 10; i++) {
			int[] result = calculate(i);
			print(result);
		}
	}
}
```
메소드와 for문을 통해 복잡했던 코드를 아주 간단하게 적을 수 있었습니다. 효율적으로 그리고 가시성 좋게 코딩하기에 매우 중요한 부분이니 좀 더 반복숙달 하여야겠습니다.

## 구구단 파이널 미션

* 첫번째 미션 : 
  * 사용자가 입력한 값에 따라 크기가 다른 구구단을 계산해 출력한다.
  * 예를 들어 사용자가 8을 입력하면 팔팔단, 19를 입력하면 십구십구단(2 * 1에서 19 * 19)을 계산해 출력한다.
  * 이 요구사항은 앞의 실습을 소화했으면 구현할 수 있기 때문에 생략한다.
```
import java.util.Scanner;

public class final_mission {
	 public static void main(String[] args) {
		 System.out.println("출력하고 싶은 단은?");
		 Scanner scanner = new Scanner(System.in);
		 	int j = scanner.nextInt();
		 	
		 	int[] result = new int[j];
			for(int i=0; i < result.length; i++) {
				result[i] =  j  * (i + 1);      // 계산 결과를 배열에 저장   
			}
		
			for(int i=0; i <result.length; i++) {
				System.out.println(result[i]);  // 계산 결과를 화면에 출력
		 }
	}
}

```
* 두번째미션 :
  * 사용자가 입력한 값에 따라 크기가 다른 구구단을 계산해 출력한다.
  * 예를 들어 사용자가 "8,7"과 같은 문자열을 입력하면 팔칠단을 구현한다. 팔칠단은 2 * 1 ... 2 * 7, 3 * 1 ..., 8 * 1 ... 8 * 7 까지 구현하는 것을 의미한다.
```
import java.util.Scanner;

public class final_mission {
	 public static void main(String[] args) {
		 System.out.println("출력하고 싶은 단은?");
		 Scanner scanner = new Scanner(System.in);
		 	String inputValue = scanner.nextLine();
		 	String[] splitedValue = inputValue.split(",");
		 	int first = Integer.parseInt(splitedValue[0]);
		 	int second = Integer.parseInt(splitedValue[1]);
		 	
		 	int[] result = new int[second];
		 			for(second=0; second < result.length; second++) {
		 				result[second] = first * (second + 1);
		 			}
		 	for(second=0; second < result.length; second++) {
		 		System.out.println(result[second]);
		 }
	}
}

```
아직 명확하게 내 생각을 코딩으로 구현하지 못하지만 다음 달력미션과 코드100제 등 반복적으로 코딩을 연습하면 
내가 생각하는 모습들을 코딩으로 구현하는 시점이 오면 좋겠다.


