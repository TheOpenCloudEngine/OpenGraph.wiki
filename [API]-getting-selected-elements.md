	$(me.getRootElement()).find("[_selected=true]").each(function (idx, item) {
		if(item.shape.TYPE == 'EDGE')
			return;
			
		if(maxX == 0){
			maxX = item.shape.geom.boundary._rightCenter.x;
		}else{
			maxX = maxX < item.shape.geom.boundary._rightCenter.x ? item.shape.geom.boundary._rightCenter.x : maxX;
		}
	});
