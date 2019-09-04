 String path = Main.class.getResource("/").getPath();  --如果目录带有空格的话，会出现空格是乱码，其他正常  
 path ='/D:/pbossTrunk/pboss-lab/lab-configutil/target/classes/'    --正常的目录  
 path ='/D:/pboss%2%Trunk/pboss-lab/lab-configutil/target/classes/'   --异常目录  
 File file = new File(path);  --这样就得不到对应目录下的文件。就会出现空指针异常。