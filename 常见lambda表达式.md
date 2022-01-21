lambda表达式集合的操作：
（1）、遍历集合
          list.forEach(a -> {
            System.out.println(a);
        });
count：
       计算满足条件的数量
       Long count =  list.stream().filter(student -> student.age>10).count();

map:
        如果有一个函数可以将一种类型的值转换成另外一种类型，map 操作就可以 使用该函数，将一个流中的值转换成一个新的流
        List<String> collected = list.stream().map(Student::getName).collect(toList());

max和min:
        查找最大、最小元素
        Optional<Student> s = list.stream().min(Comparator.comparing(student -> student.age));

reduce：reduce 操作可以实现从一组值中生成一个值
        list1.stream().reduce(0, (a, b) -> a+b);

      

      
         

