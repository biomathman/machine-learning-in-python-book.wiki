```def find_plateau_centers(Z,xmin,xmax,ymin,ymax):
    U=np.unique(Z)
    centers=[]
    for x in U:
        locs=[]
        for ix in np.arange(xmin,xmax,1):
            for iy in np.arange(ymin,ymax,1):
                zval=Z[int(iy-ymin)][int(ix-xmin)]
                if zval==x:
                    locs.append((ix,iy))
        center=list(np.mean(locs,axis=0))
        centers.append((x,center))
    return(centers)```