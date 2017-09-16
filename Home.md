1.查看一个java对象占用的内存
	http://bbs.csdn.net/topics/390612689?page=1
	System.gc();
        long total = Runtime.getRuntime().totalMemory(); // byte
        long m1 = Runtime.getRuntime().freeMemory();
        System.out.println("before:" + (total - m1));
		
	http://www.cnblogs.com/hushaojun/p/4944619.html
	谈谈Runtime类中的freeMemory,totalMemory,maxMemory几个方法
	
2.fileChannel
	http://www.jianshu.com/p/c6d30f7bad35
	Java NIO 还需要继续深入了解

3.流式文件读写

4.IOUtils.copy()
	查看源码，发现通过调用
	public static long copyLarge(InputStream input, OutputStream output) throws IOException {
        return copyLarge(input, output, new byte[4096]);
    }
	public static long copyLarge(InputStream input, OutputStream output, byte[] buffer) throws IOException {
        long count = 0L;

        int n;
        for(boolean var5 = false; -1 != (n = input.read(buffer)); count += (long)n) {
            output.write(buffer, 0, n);
        }

        return count;
    }
	上面两个方法实现，也就意味着每次读取4096大小的byte[]数组，内存占用小。
	流式+缓冲实现。
	
5.http的流式？ ResponseEntity 
	使用IOUtils.copy 复制到的OutputStream
	继续看github上面的那个代码 改成java 1.7的就可以
	
6.多线程 不同断点 会占用更多资源么？
	google下 断点续传