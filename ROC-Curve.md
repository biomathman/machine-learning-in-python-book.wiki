```
def ROC(Y,Prob):
    if (len(Y)!=len(Prob)):
        print("Length mismatch")
        return([])
    
    P=sum(Y); N=len(Y)-P

    if (P<1) or (N<1):
        print("There must be both postive and negative examples")
        return([])
    
    py_pairs = sorted(zip(Prob, Y), reverse=True)

    FP=0; TP=0
    ROC_CURVE=[]
    pprev=float("-inf")
    
    for p,y in py_pairs:
        if p != pprev:
            ROC_CURVE.append([FP/N, TP/P])
            pprev=p
        if y>0:
            TP+=1
        else:
            FP+=1
     
    ROC_CURVE.append([FP/N, TP/P])
    return(ROC_CURVE)'''