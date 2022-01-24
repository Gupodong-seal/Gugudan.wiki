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




