# HeatMap---R

Data = read.table("G:/R Course/SRP029880.raw_counts.tsv")
  Annotation = read.table ("G:/R Course/SRP029880.raw_counts.tsv" , sep = "\t")

 library(pheatmap)
  library(RColorBrewer)

######################Preparation of DATA

   Data = Data[,-11]
  
    class(Data)
  
   Data = as.matrix(Data)

  class(Data)

  Var = apply(X = Data, MARGIN = 1, FUN = var)
  
  x = as.data.frame(Var)
  
  selectedGenes <- names(Var[order(Var, decreasing = T)][1:100])
  Final_Data = Data[selectedGenes,]

  pheatmap(mat = Final_Data )
  pheatmap(mat = Final_Data , scale = "row",cluster_rows = T, cluster_cols = T,
           cutree_cols =  2, show_rownames = T, fontsize_row = 3 ,
           main = "The HeatMap", annotation_col = Annotation )
  
  #######Color chaning:

  pheatmap(mat = Final_Data , scale = "row",cluster_rows = T, cluster_cols = T,
           cutree_cols =  2, show_rownames = T, fontsize_row = 3 ,
           main = "The HeatMap", color =  brewer.pal (n=9,name= "RdBu") )
  
  pheatmap(mat = Final_Data , scale = "row",cluster_rows = T, cluster_cols = T,
           cutree_cols =  2, show_rownames = T, fontsize_row = 3 ,
           main = "The HeatMap", color = ggsci::pal_cosmic()(9) )
  
  RColorBrewer::display.brewer.all()
  RColorBrewer::brewer.pal.info
  RColorBrewer::display.brewer.pal(n = 9, name = "PuBu")
  RColorBrewer::brewer.pal(n = 9, name = "RdBu")
  
