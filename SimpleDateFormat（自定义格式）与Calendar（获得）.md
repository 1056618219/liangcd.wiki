从 JDK 1.1 开始，应该使用Calendar 类实现日期和时间字段之间转换，使用DateFormat 类来格式化和解析日期字符串。  
Date 中的相应方法已废弃。  

# SimpleDateFormat
SimpleDateFormat是DateFormat的一个优秀的实现类，它增强了一个重要的性质。它允许自定义格式输出模板。构造SimpleDateFormat实例的时候，可以传入一个pattern作为输出模板。看个例子：   
```
    public static void main(String[] args) {
        Calendar c = Calendar.getInstance();   --获得对象
        // 使用format()方法将日期转换为指定格式的文本
        SimpleDateFormat sm = new SimpleDateFormat("yyyy年MM月dd日 E HH时mm分ss秒");  
        // 调用format()方法，将日期转换为字符串并输出
        System.out.println(sm.format(c.getTime()));     --2017年05月29日 星期一 20时25分31秒
       
        // 使用parse()方法将文本转换为日期
        String d = "2018-5-7 15:05:36";
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        // 调用parse()方法，将字符串转换为日期
        Date date = sdf.parse(d);
        System.out.println(date);    --Mon May 07 15:05:36 CST 2018
        
        sdf.setLenient(false);
        sdf.parse("2019/22/1");   --出现异常

        SimpleDateFormat.setLenient(true/false)  
        --true为自动计算日期 如：2019/22/1   这个日期不合规范的，所以就进行计算，计算得2020/10/1
        --false就不会把你输入的日期进行计算，如22就是不合法日期，直接异常。
    }
```
上述的代码中，字符串yyyy年MM月dd日 E HH时mm分ss秒就是一个模板pattern，其中：

yyyy表示使用四位数字输出年份
MM表示使用两位数字表示月份
dd表示使用两位数字表示日
E表示星期几
HH表示使用两位数字表示小时（24以内）
mm和ss分别表示分钟和秒数


# Calendar 类
以前我们是可以使用Date来处理日期年月日的，但是由于该类不支持国际化等原因，现在其中大部分方法被注解，不再推荐使用，现在的Date类更像是代表着某一个时刻的对象，而处理年月日的这种转换则完全交给了Calendar类处理。所以Calendar目前是日期时间处理中的核心类
```
        Calendar calendar = Calendar.getInstance();  //获得对象
        int year = c.get(Calendar.YEAR); // 获取年
        int month = c.get(Calendar.MONTH) + 1; // 获取月份，0表示1月份  11表示12月份
        int day = c.get(Calendar.DAY_OF_MONTH); // 获取日期
        int hour = c.get(Calendar.HOUR_OF_DAY); // 获取小时
        int minute = c.get(Calendar.MINUTE); // 获取分钟
        int second = c.get(Calendar.SECOND); // 获取秒

        System.out.println("当前时间：" + year + "-" + month + "-" + day + " " + hour + ":" + minute + ":" + second);

        Date date = c.getTime(); // 将Calendar对象转换为Date对象
        Long time = c.getTimeInMillis(); // 获取当前毫秒数
        System.out.println("当前时间：" + date);
        System.out.println("当前毫秒数：" + time);
 
   
        c.add(Calendar.DAY_OF_MONTH, 2);//表示在默认的当前日期上加两天
        c.set(Calendar.DAY_OF_MONTH,2);//表示直接将日期设置为本月2号
        -set 表示直接设值 不考虑原来的时间值
        -add 表示在原有的基础上进行加减value

```