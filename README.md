# OOP2026



<details>
	<summary>
		
## 1-4
</summary>
<details>
	<summary>	
	### Homework 1
		</summary>
	
<blockquote>
	<details>
		<summary>code</summary>
		
```java
public class HelloWorld {
    public static void main(String []args){
       for(int i=0; i<10; i++) {
           for(int j=0; j<=i; j++) {
               System.out.print("#");
       }
           for(int j=i; j<10; j++) {
               System.out.print(" ");
           }
          
           System.out.println();
   }
   for(int i=0; i<10; i++) {
           for(int j=0; j<=i; j++) {
               System.out.print("");
       }
           for(int j=i; j<10; j++) {
               System.out.print("#");
           }
           System.out.println();
   }
   for(int i=10; i>0; i--) {
           for(int j=0; j<=i; j++) {
               System.out.print(" ");
       }
           for(int j=i; j<10; j++) {
               System.out.print("#");
           }
           System.out.println();
   }
  for(int i=0; i<10; i++) {
           for(int j=0; j<=i; j++) {
               System.out.print(" ");
       }
           for(int j=i; j<10; j++) {
               System.out.print("#");
           }
           System.out.println();
   }
    }


}
```

</details>
</blockquote>
<blockquote>
<details>
	<summary>image</summary>
	
![Alt homework1](./images/homework1.jpg)
</details>
</blockquote>
</details>

<details>
	<summary>
		### Homework 2
		</summary>
<blockquote>
<details>
	<summary>code</summary>

```java
public class pivo {
	public static void main(String []args){
	int a = 1, b = 1, c;
		System.out.print("1 1 ");

		for(int i=0; i<18; i++) {
			c = a + b;
			System.out.print(c+" ");
			a = b;
			b = c;
		}  
	}	
}
```

</details>
</blockquote>
<blockquote>
<details>
	<summary>image</summary>

![Alt homework2](./images/homework2.jpg)
</details>
</blockquote>
</details>

<details>
	<summary>	
	### Homework 3
		</summary>

<blockquote>
<details>
	<summary>code</summary>


```java
public class golden_ratio{
	public static void main(String []args) {
		double a=1 ,b=1, ratio;
		
		for(int i =0;i<20;i++)
		{
			ratio = a+b;
			System.out.printf("%.8f \n", ratio/a);
			b=a;
			a=ratio;
		}
	}
	
}
```

</details>
</blockquote>
<blockquote>
<details>
	<summary>image</summary>

![Alt homework3](./images/homework3.jpg)
</details>
</blockquote>
</details>

<details>
	<summary>
		### Homework 4
		</summary>

<blockquote>
<details>
	<summary>code</summary>
	
```java
public class multiplication_table {
	public static void main(String []args) {
		for(int i=1;i<10;i++) {
			for(int j=1;j<10;j++) {
				System.out.printf("%d*%d=%d ",j,i,j*i);
			}
			System.out.println();
		}
	}
}
```
				
</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>
	
![Alt homework4](./images/homework4.jpg)
</details>
</blockquote>
</details>
</details>

<details>
	<summary> 
		
## 5-8
</summary>
<details>
	<summary>
		### Homework 5
	</summary>
<blockquote>
<details>
	<summary>code</summary>

```java
public class Pi_calc {

	   public static void main(String[] args)
	  {
	    double pi = 0;      

	    for(int i = 10_000; i <= 100_000; i += 10_000)
	    {
	        double variablePart = 0;
	        for(int j = 1; j <= i; j++)
	        {
	            variablePart += (Math.pow(-1, j+1) / ((2 * j) - 1));
	        }
	        pi = 4 * variablePart;
	        System.out.printf("For i = %d\npi = %12.9f\n", i,pi);
	    }
	    System.out.println();
	    pi=0;
	    for(int j=0;j<1000;j++) {
	    	pi+=Math.pow(-3, -j)/(2*j+1);
	    }
	    pi*=Math.sqrt(12);
	    System.out.println("pi ="+pi);
	    
	  }
```

</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>

![Alt homework5](./images/homework5.jpg)
</details>
</blockquote>
</details>

<details>
	<summary>
		### Homework 6
	</summary>
<blockquote>
<details>
	<summary>code</summary>

```java
public class BinomialCoefficients {

	public static void main(String []args) {
		int n = 7;
		int arr[][] = new int[n][n];
		
		for(int i=0;i<n;i++) {
			for(int j=0;j<=i;j++) {

				if(j==0||j==i)
					arr[i][j] = 1;
				else
				arr[i][j] = arr[i-1][j-1]+arr[i-1][j];
				System.out.print(arr[i][j]+" ");
			}
			System.out.println();
	}	
}
}
```

</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>

![Alt homework6](./images/homework6.jpg)
</details>
</blockquote>
</details>

<details>
	<summary>
		### Homework 7
	</summary>

<blockquote>
<details>
	<summary>code</summary>

```java
public class Soting_al {
	public static void main (String[] args) {
		int data[] = new int[20];
		for(int i=0; i<20; i++)
		    data[i]=(int)(Math.random()*100);
		for(int i=0; i<20; i++)
		    System.out.println(data[i]);
		System.out.println();
		
		for(int i=0; i<20; i++) {
			int a=data[i];
			if(i>0) {
				for(int j=0;j<20;j++) {
					if(a>data[j]) {
						a=data[j];
						data[j]=data[i];
						data[i]=a;			
					}
				}
			
			}
		}
		for(int i=0; i<20; i++)
		    System.out.println(data[i]);
	}
```

</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>
	
![Alt homework7](./images/homework7.jpg)
</details>
</blockquote>
</details>


<details>
	<summary>
		### Homework 8
	</summary>
<blockquote>
<details>
	<summary>code</summary>

```java
public class Report_card {
	public static void main(String []args){
	int score[][] = new int[30][6];
	
	for (int i=0;i<30;i++) {
		int sum=0;
		for(int j=0;j<6;j++) {
			
			if(j<1)
				score[i][j]= i+1;
			else if(j<5) {
				score[i][j]=(int)(Math.random()*100);
			}
			else if(j<6) {
				for(int k=1;k<5;k++)
					sum += score[i][k];
				score[i][j]=sum;
			}
			System.out.printf("%d ",score[i][j]);

		}
		System.out.println();

	}
	}
}
```

</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>

![Alt homework8](./images/homework8.jpg)
</details>
</blockquote>

</details>
</details>

<details>
	<summary> 
		
## 9-12
</summary>
<details>
	<summary>
		### Homework 9
	</summary>
<blockquote>
<details>
	<summary>code</summary>	
	
```java
public class bianry_decimal {
	public static void main(String []args){
		int a=(int)(Math.random()*100);

		System.out.println(a);		
		ba(a);
		
	}
static void ba(int a) {
	if (a<=0)
		return;
	else {
		ba(a/2);
		System.out.printf("%d",a%2);
		}
	}
}
```
</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>
	
![Alt homework9](./images/homework9.jpg)	
</details>
</blockquote>
</details>

<details>
	<summary>
	### Homework 10
	</summary>
<blockquote>
<details>
	<summary>code</summary>

```java
public class histogram {
	public static void main(String []args){
		int his[]= new int[100];
		int cnt=0,sum[]=new int[10],k=0;
		while (k<10) {
			for(int j=0;j<100;j++)
			{
				his[j]=(int)(Math.random()*100);
				//System.out.println(his[i]);
				cnt+=1;
				if(cnt%9==0) {
					for(int n=j;n>j-10;n--) {
						sum[k]+=his[j];	
					}	
			}
		}
			sum[k]/=100;
			//System.out.println(sum[k]);
			k++;		
		}
		k=0;
		while (k<10) {
			System.out.printf("%d ~ %d ",k*10,k*10+9);
			for(int i=0;i<sum[k];i++) {
				System.out.print("#");
			}
			System.out.println();
			k++;
		}	
	}
}
```
</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>

![Alt homework10](./images/homework10.jpg)	
</details>
</blockquote>
</details>


<details>
	<summary>
		### Homework 11
	</summary>
<blockquote>
<details>
	<summary>code</summary>
	
```java
public class mean {
	public static void main(String[] args) {
		int n = 10;
		double ari, geo, har, sum1 = 0, sum2 = 1, sum3 = 0;
		int num[] = new int[n];
		
		for (int i = 0; i < n; i++) {
			num[i] = (int) (Math.random() * n);
			sum1 += num[i];
			sum2 *= num[i];
			sum3 += 1.0 / num[i];
		}
		ari = sum1 / n;
		geo = Math.pow(sum2, 1.0 / n);
		har = n / sum3;
		for (int i = 0; i < n; i++) {
			int a = num[i];
			if (i > 0) {
				for (int j = 0; j < n; j++) {
					if (a > num[j]) {
						a = num[j];
						num[j] = num[i];
						num[i] = a;
					}
				}

			}
		}
		if (n%2==0) {
			mid1=num[(n/2)-1];
			mid2=num[n/2];
			mid = (mid1+mid2)/2.0;
		}	
		else
			mid = num[n/2];
		System.out.printf("ari : %f\ngeo : %f\nhar : %f\nmid : %f\n", ari, geo, har,mid);
		//for (int i = 0; i < n; i++)
		//	System.out.print(num[i] + " ");
	}
}

```

</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>

![Alt homework11](./images/homework11.jpg)	
</details>
</blockquote>
</details>


<details>
	<summary>
		### Homework 12
	</summary>
<blockquote>
<details>
	<summary>code</summary>
	
```java
	not codig
```
</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>
	
![Alt homework12](./images/homework12.jpg)	
</details>
</blockquote>

</details>
</details>
<details>
	<summary>
		
## 13-15
</summary>
<details>
	<summary>
		### Homework 13
	</summary>
<blockquote>
<details>
	<summary>code</summary>
	
```java
import java.util.Scanner;
public class calc {
  public static void main(String[] args) {
	  int result;
    while(true) {
      Scanner scanner = new Scanner(System.in);
      String inputString = scanner.nextLine();
      System.out.println(inputString);
      String[] arrOfStr = inputString.split(" "); 
      for (String a : arrOfStr) 
        System.out.println(a);
      if(arrOfStr[1].equals("+")) { 
    	  result = Integer.parseInt(arrOfStr[0])+Integer.parseInt(arrOfStr[2]);
      	System.out.println(result);
      	}
      if(arrOfStr[1].equals("-")) { 
    	  result = Integer.parseInt(arrOfStr[0])-Integer.parseInt(arrOfStr[2]);
    	System.out.println(result);
    	}
      if(arrOfStr[1].equals("*")) { 
    	  result = Integer.parseInt(arrOfStr[0])*Integer.parseInt(arrOfStr[2]);
      	System.out.println(result);
      	}
      if(arrOfStr[1].equals("/")) { 
    	  result = Integer.parseInt(arrOfStr[0])/Integer.parseInt(arrOfStr[2]);
      	System.out.println(result);
      	}
  }
}
}
```

</details>
</blockquote>

<blockquote>
<details>
	<summary>image</summary>

![Alt homework13](./images/homework13.jpg)	
</details>
</blockquote>

</details>

<details>
	<summary>
	### Homework 14
	</summary>

<blockquote>	
<details>
	<summary>
		 class 
	</summary>
	
```java
public class Num {
	int num[];
	Num(int num[]) {
		this.num = num;
	}
	double getTotal(int n) {
		double sum1=0,sum2=1,sum3=0;
		for(int i=0; i<num.length; i++) {
			sum1+=num[i];
			sum2*=num[i];
			sum3+=1.0/num[i];
		}
		if(n==1)
			return sum1;
		else if(n==2)
			return sum2;
		else
			return sum3;
	}
	double getArithmaticMean() {
		return getTotal(1)/num.length;
	}
	double getHarmonicMean() {
		return Math.pow(getTotal(2),1.0/num.length);
	}
	double getGeometricMean() {
		return num.length/getTotal(3);
	}	
	int getMedian() {
		//sorting();
		int mid1,mid2;
		if (num.length%2==0) {
			mid1=num[(num.length/2)-1];
			mid2=num[num.length/2];
			return (mid1+mid2)/2;
		}	
		else
			return num[num.length/2];
		
	}
	void sorting() {
		for (int i = 0; i < num.length - 1; i++) {
		    for (int j = i + 1; j < num.length; j++) {
		        if (num[i] > num[j]) {
		            int a = num[i];
		            num[i] = num[j];
		            num[j] = a;
		        }
		    }
		}
	}
	void drawHistogram(int start, int end, int binCount, int scale) {
	    //sorting();

	    int[] sum = new int[binCount];
	    int width = (end - start) / scale;

	    for (int i = 0; i < num.length; i++) {
	        if (num[i] >= start && num[i] <= end) {
	            int k = (num[i] - start) / width;

	            if (k == binCount) {
	                k--;
	            }

	            sum[k]++;
	        }
	    }

	    for (int k = 0; k < binCount; k++) {
	        int binStart = start + k * width;
	        int binEnd = binStart + width;

	        System.out.printf("%2d~%2d : ", binStart, binEnd);

	        for (int j = 0; j < sum[k] * scale; j++) {
	            System.out.print("#");
	        }
	        System.out.println();
	        //System.out.println(" (" + sum[k] + ")");
	    }
	}
	void display() {
		sorting();
		System.out.printf("%3d :", num.length);		
		for(int i=0; i<num.length; i++) System.out.printf("%3d ", num[i]);
		System.out.println();

	}
}

```
</details>
</blockquote>

<blockquote>
<details>
	<summary>
		 use 
	</summary>
		
```java
public class numtest {
	public static void main(String[] args) {
		int size=100;
		int data[]=new int[size];
		for(int i=0; i<size; i++) data[i]=(int)(Math.random()*100);
		Num obj = new Num(data);
		obj.display();
		System.out.printf("Arithmetic Mean : %5.2f\n", obj.getArithmaticMean());
		System.out.printf("Geometric Mean : %5.2f\n", obj.getGeometricMean());		
		System.out.printf("Harmonic Mean : %5.2f\n", obj.getHarmonicMean());	
		System.out.printf("Median Mean : %d\n", obj.getMedian());	
		obj.drawHistogram(0,100,10,10);// min, max, bin_size, display_scale;
	}
}
```
</details>
</blockquote>
<blockquote>
<details>
	<summary>image</summary>

![Alt homework14](./images/homework14.jpg)	
</details>
</blockquote>

</details>


<details>
	<summary>
		### Homework 15
	</summary>
	
```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.*;
import java.util.List;

public class Game2048 extends JPanel {
    static final int SIZE = 4;
    private static final int TILE = 100, GAP = 12, TOP = 80;
    private static final int WIDTH = SIZE * TILE + (SIZE + 1) * GAP;

    final int[][] board = new int[SIZE][SIZE];
    private final Random random = new Random();
    int score;
    private boolean won, keepPlaying;

    enum Direction { LEFT, RIGHT, UP, DOWN }

    public Game2048() {
        setPreferredSize(new Dimension(WIDTH, WIDTH + TOP));
        setFocusable(true);
        addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                handleKey(e.getKeyCode());
            }
        });
        reset();
    }

    void reset() {
        for (int[] row : board) Arrays.fill(row, 0);
        score = 0;
        won = false;
        keepPlaying = false;
        addRandomTile();
        addRandomTile();
        repaint();
    }

    private void handleKey(int key) {
        if (key == KeyEvent.VK_R) {
            reset();
            return;
        }
        if (won && !keepPlaying) {
            if (key == KeyEvent.VK_C) {
                keepPlaying = true;
                repaint();
            }
            return;
        }
        Direction dir;
        switch (key) {
            case KeyEvent.VK_LEFT:  case KeyEvent.VK_A: dir = Direction.LEFT;  break;
            case KeyEvent.VK_RIGHT: case KeyEvent.VK_D: dir = Direction.RIGHT; break;
            case KeyEvent.VK_UP:    case KeyEvent.VK_W: dir = Direction.UP;    break;
            case KeyEvent.VK_DOWN:  case KeyEvent.VK_S: dir = Direction.DOWN;  break;
            default: return;
        }
        // 보드가 실제로 변했을 때만 새 타일 생성
        if (move(dir)) {
            addRandomTile();
            repaint();
        }
    }

    boolean move(Direction dir) {
        boolean moved = false;
        for (int line = 0; line < SIZE; line++) {
            int[] before = new int[SIZE];
            for (int i = 0; i < SIZE; i++) {
                Point p = position(dir, line, i);
                before[i] = board[p.y][p.x];
            }
            int[] after = merge(before);
            if (!Arrays.equals(before, after)) moved = true;
            for (int i = 0; i < SIZE; i++) {
                Point p = position(dir, line, i);
                board[p.y][p.x] = after[i];
            }
        }
        return moved;
    }

    // 이동 방향의 앞쪽 칸이 index 0이 되도록 좌표 변환
    private Point position(Direction dir, int line, int i) {
        switch (dir) {
            case LEFT:  return new Point(i, line);
            case RIGHT: return new Point(SIZE - 1 - i, line);
            case UP:    return new Point(line, i);
            default:    return new Point(line, SIZE - 1 - i);
        }
    }

    // 한 줄을 앞으로 밀고 합치기 (타일당 한 번만 합쳐짐)
    private int[] merge(int[] line) {
        int[] result = new int[SIZE];
        int index = 0;
        boolean canMerge = false;
        for (int value : line) {
            if (value == 0) continue;
            if (canMerge && result[index - 1] == value) {
                result[index - 1] *= 2;
                score += result[index - 1];
                if (result[index - 1] == 2048) won = true;
                canMerge = false;
            } else {
                result[index++] = value;
                canMerge = true;
            }
        }
        return result;
    }

    private void addRandomTile() {
        List<Point> empty = new ArrayList<>();
        for (int y = 0; y < SIZE; y++)
            for (int x = 0; x < SIZE; x++)
                if (board[y][x] == 0) empty.add(new Point(x, y));
        if (empty.isEmpty()) return;
        Point p = empty.get(random.nextInt(empty.size()));
        board[p.y][p.x] = random.nextInt(10) == 0 ? 4 : 2;
    }

    boolean isGameOver() {
        for (int y = 0; y < SIZE; y++) {
            for (int x = 0; x < SIZE; x++) {
                if (board[y][x] == 0) return false;
                if (x + 1 < SIZE && board[y][x] == board[y][x + 1]) return false;
                if (y + 1 < SIZE && board[y][x] == board[y + 1][x]) return false;
            }
        }
        return true;
    }

    @Override
    protected void paintComponent(Graphics graphics) {
        super.paintComponent(graphics);
        Graphics2D g = (Graphics2D) graphics.create();
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        g.setColor(new Color(0xFAF8EF));
        g.fillRect(0, 0, getWidth(), getHeight());

        g.setColor(new Color(0x776E65));
        g.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 36));
        g.drawString("2048", GAP, 50);
        g.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 18));
        String text = "점수: " + score;
        g.drawString(text, WIDTH - GAP - g.getFontMetrics().stringWidth(text), 35);
        text = "R: 다시 시작";
        g.drawString(text, WIDTH - GAP - g.getFontMetrics().stringWidth(text), 62);

        g.setColor(new Color(0xBBADA0));
        g.fillRoundRect(0, TOP, WIDTH, WIDTH, 12, 12);

        for (int y = 0; y < SIZE; y++) {
            for (int x = 0; x < SIZE; x++) {
                int value = board[y][x];
                int px = GAP + x * (TILE + GAP);
                int py = TOP + GAP + y * (TILE + GAP);
                g.setColor(tileColor(value));
                g.fillRoundRect(px, py, TILE, TILE, 10, 10);
                if (value == 0) continue;
                g.setColor(value <= 4 ? new Color(0x776E65) : Color.WHITE);
                int fontSize = value < 100 ? 44 : value < 1000 ? 38 : value < 10000 ? 32 : 26;
                g.setFont(new Font(Font.SANS_SERIF, Font.BOLD, fontSize));
                drawCentered(g, String.valueOf(value), px + TILE / 2, py + TILE / 2);
            }
        }

        if (won && !keepPlaying) {
            drawOverlay(g, "2048 달성!", "C: 계속하기   R: 다시 시작");
        } else if (isGameOver()) {
            drawOverlay(g, "게임 오버", "R: 다시 시작");
        }
        g.dispose();
    }

    private void drawOverlay(Graphics2D g, String title, String guide) {
        g.setColor(new Color(250, 248, 239, 210));
        g.fillRoundRect(0, TOP, WIDTH, WIDTH, 12, 12);
        g.setColor(new Color(0x776E65));
        g.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 42));
        drawCentered(g, title, WIDTH / 2, TOP + WIDTH / 2 - 25);
        g.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 18));
        drawCentered(g, guide, WIDTH / 2, TOP + WIDTH / 2 + 30);
    }

    private void drawCentered(Graphics2D g, String s, int cx, int cy) {
        FontMetrics fm = g.getFontMetrics();
        g.drawString(s, cx - fm.stringWidth(s) / 2, cy + (fm.getAscent() - fm.getDescent()) / 2);
    }

    private Color tileColor(int value) {
        switch (value) {
            case 0:    return new Color(0xCDC1B4);
            case 2:    return new Color(0xEEE4DA);
            case 4:    return new Color(0xEDE0C8);
            case 8:    return new Color(0xF2B179);
            case 16:   return new Color(0xF59563);
            case 32:   return new Color(0xF67C5F);
            case 64:   return new Color(0xF65E3B);
            case 128:  return new Color(0xEDCF72);
            case 256:  return new Color(0xEDCC61);
            case 512:  return new Color(0xEDC850);
            case 1024: return new Color(0xEDC53F);
            case 2048: return new Color(0xEDC22E);
            default:   return new Color(0x3C3A32);
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("2048");
            Game2048 game = new Game2048();
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.add(game);
            frame.pack();
            frame.setResizable(false);
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
            game.requestFocusInWindow();
        });
    }
}

```

![Alt homework15](./images/homework15.jpg)	
</details>



</details>
