console.log('run success')
defineClass("DDModifyReasonView"),{
    
	 pickerView_numberOfRowsInComponent: function(pickerView, component) {
		var content = self.dataAry().length;
		return content;
   }
}
