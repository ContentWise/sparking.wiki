RDD = (item1,item2,cos_sim(item1,item2))
If you need to take for example the K closests items to each one, you could that without using any for/iteraticva approach.

    ## first: join RDD with itself on item1 key
    temp = RDD.map(lambda x: (x[0],(x[1],x[2]))).join(RDD.map(lambda x: (x[0],(x[1],x[2]))))
    ====> (item1, (item2a,cosSim(item1,item2a), (item2b,cosSim(item1,item2b))

    ## second: assign 1 if the first score is higher than second (i.e.item2b is closer to item1 than item2a, else 0
    temp2 = temp.map(lambda x: ((x[0],x[1][0]),1 if x[1][1] > x[1][0] else 0)
  
    ### third: reduceByKey to compute the rank
    temp2.reduceByKey(lambda x,y: x+y)

