移动端弹窗

function layer(ops){
	
	var layerText=ops.layerText,
		autoClose=ops.autoClose,
		layerKind=ops.layerKind;
	
	var _html="";
	
	
	if(layerKind=="confirm"){
		_html='<div class="layer-table">'+
		    	'<div class="table-cell">'+
		    		'<div class="layer-con">'+
		    			'<div class="layer-text">'+layerText+'</div>'+
		    			'<div class="layer-btn">'+
		    				'<a href="javascript:;" class="confirm cancle-bnt">取消</a>'+
		    				'<a href="javascript:;" class="confirm confirm-bnt">确定</a>'+
		    			'</div>'+
		    		'</div>'+
		    	'</div>'+
		    '</div>';
	};
	
	if(layerKind=="alert"){
		_html='<div class="layer-table">'+
    	'<div class="table-cell">'+
    		'<div class="layer-con">'+
    			'<div class="layer-text">'+layerText+'</div>'+
    			'<div class="layer-btn">'+
    				'<a href="javascript:;" class="confirm-bnt">确定</a>'+
    			'</div>'+
    		'</div>'+
    	'</div>'+
    '</div>';
		
	};

	$("body").append(_html);
	stopScroll();
	/*生成弹窗*/	
	function closeLayer(){
		$("body .layer-table").fadeOut('slow',function(){
			$("body .layer-table").remove();
			ableScroll();
			if(ops.callback){
				ops.callback();
			}
		});
	};//关闭弹窗/有返回调用函数
	function closeLayer1(){
		$("body .layer-table").fadeOut('slow',function(){
			$("body .layer-table").remove();
			ableScroll();
		});
	};//关闭弹窗/无返回调用函数
	
	if(autoClose){
		setTimeout(function(){
			closeLayer1();
		},2000)
	};//自动关闭

	$("body").on("click",".layer-btn a.confirm-bnt",function(){
		closeLayer();
	});//点击确定按钮关闭
	$("body").on("click",".layer-btn a.cancle-bnt",function(){
		closeLayer1();
	});//点击确定按钮关闭
};

var mo=function(e){e.preventDefault();};
/***禁止滑动***/
function stopScroll(){
        document.body.style.overflow='hidden';        
        document.addEventListener("touchmove",mo,false);//禁止页面滑动
}

/***取消滑动限制***/
function ableScroll(){
        document.body.style.overflow='';//出现滚动条
        document.removeEventListener("touchmove",mo,false);        
}