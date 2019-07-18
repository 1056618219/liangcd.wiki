dom4j是一套非常优秀的java开源api，主要用于读写xml文档，具有性能优异、功能强大、和非常方便使用的特点。   另外xml经常用于数据交换的载体，像调用webservice传递的参数，以及数据做同步操作等等，   所以使用dom4j解析xml是非常有必要的。
通过dom4j可以很轻松从xml中获取内容或者将string转换为xml并输出为xml文档。

当您使用 SAX API 时，所有输入都从使用 org.xml.sax.InputSource 类开始。这个类包含在 SAX API 中，并且提供了输入规范（通过类似于文件或 I/O 流的标准 Java 构造），同时还提供一个公用的系统标识。 接着，SAX 在解析时从 InputSource 抽取这些信息，从而能够解析外部实体以及其它特定于文档来源的资源。虽然可以不用InputSource，有重载方法，但最好用InputSource作为传参。因为重载方法就是把传参转化为InputSource对象。

DocumentHelper.parseText方法  解析xml，这个类已经把解析xml的语句封装好，只需要调用即可。
    public static Document parseText(String text) throws DocumentException {
        Document result = null;
        SAXReader reader = new SAXReader();
        String encoding = getEncoding(text);
        InputSource source = new InputSource(new StringReader(text));
        source.setEncoding(encoding);
        result = reader.read(source);
        if (result.getXMLEncoding() == null) {
            result.setXMLEncoding(encoding);
        }

        return result;
    }

否则手写代码
       SAXReader reader = new SAXReader();
        File xmlfile = new File("D:/books.xml");
        String xml = "<books><book><author>Thomas</author><title>Java从入门到放弃</title><publisher>UCCU</publisher>" +
                "</book><book><author>小白</author><title>MySQL从删库到跑路</title><publisher>GoDie</publisher></book>" +
                "<book><author>PHPer</author><title>BestPHP</title><publisher>PHPchurch</publisher></book></books>";
        Document fileDocument = reader.read(xmlfile);//从xml文件获取数据  文件与字符串的内容是一样的，一个从文件读取，一个从字符串读取，
        Document document = reader.read(new ByteArrayInputStream(xml.getBytes("utf-8")));//读取xml字符串，注意这里要转成输入流


