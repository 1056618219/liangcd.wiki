substring() 方法返回字符串的子字符串。
public String substring(int beginIndex)
或
public String substring(int beginIndex, int endIndex)

beginIndex -- 起始索引（包括）, 索引从 0 开始。

endIndex -- 结束索引（不包括）。

public class Test {
    public static void main(String args[]) {

        String Str = new String("www.runoob.com");

        System.out.print("返回值 :" );
        System.out.println(Str.substring(4) );    --www.   0123    r(4)   runoob.com  起始索引包括
 
        System.out.print("返回值 :" );
        System.out.println(Str.substring(4, 10) );   --runoob(456789)  .com(10 11 12 13)  runoob  结束索引不包括
    }
}