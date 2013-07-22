![view](https://f.cloud.github.com/assets/3860758/667569/95fcfbba-d7f5-11e2-9c38-eae3e980d6a0.png)
## why
使用Backbone的主要目的是代码可维护性好，逻辑清晰，易于交互的改动。下面以一个表单验证功能为例子
### Model
<pre>
var FormModel = Backbone.Model.extend({
	validate: function(attrs, options) {                                 //model validate
		var error = {};
		if (!attrs.username) {
			error.username = 'Please enter username';
		} else if (attrs.username.length &lt; 6) {
			error.username = 'Username is too short';
		} else if (!/^\w{6,15}$/.test(attrs.username)) {
			error.username = 'Username only include numbers and letters';
		}
		if (!attrs.email) {
			error.email = 'Please enter email';
		} else if (!/^[0-9a-z_][_.0-9a-z-]{0,31}@([0-9a-z][0-9a-z-]{0,30}\.){1,4}[a-z]{2,4}$/.test(attrs.email)) {
			error.email = 'Please enter a valid email address';
		}
		if (typeof attrs.multiple != 'undefined' && !attrs.multiple.length) {
			error.multiple = 'Please check one at lease';
		}
		if (!attrs.time) {
			error.time = 'Please choose your time';
		}
		if (!attrs.select) {
			error.select = 'Please choose your select';
		}
		if (!attrs.textarea) {
			error.textarea = 'Please enter description';
		} else if(attrs.textarea.length &lt; 20 ) {
			error.textarea = 'Description should greater than 20 charset';
		}
	  return !_.isEmpty(error) && error;
	},
	urlRoot: '/model'                                                //model url
});
</pre>

### View
交互以及业务逻辑代码主要在View层
<pre>
var FormView = Backbone.View.extend({
	el: $('#demo-form'),
	template: $('#form-template').html(),               //template get
	inputTemplate: $('#input-template').html(),         //partial template
	events: {
		'blur .js-username': 'setUsername',     //addEventListener
		'blur .js-email': 'setEmail',
		'click .js-multiple': 'setMultiple',
		'change .js-select': 'setSelect',
		'submit': 'submit'
	},
	initialize: function() {
		this.model = new FormModel;
		this.model.on('change', this.renderInput, this);      //add model change event
		this.render();
	},
	render: function() {
		this.$el.html(_.template(this.template, this.model.toJSON()));   //render template
		this.$('[name=time]').datepicker({
  		format: "yyyy-mm-dd"
	  });
		this.$('[data-toggle]').tooltip({
			container: 'body'
		});
	},
	renderInput: function() {
    //when user input value, then validate this value, then render partial input view
		this.model.isValid();
		var error = this.model.validationError || {};
		var changed = _.keys(this.model.changed);
    // only validate one attribute
		if (changed.length == 1) {
			var name = changed[0];
			return this.$('[name=' + name + ']').parents('.controls').find('.help-inline').html(_.template(this.inputTemplate, { error: error[name] || '' }));
		}
		for (var i in error) {
			if (error.hasOwnProperty(i)) {
			  this.$('[name=' + i + ']').parents('.controls').find('.help-inline').html(_.template(this.inputTemplate, { error: error[i] }));
			}
		}
	},
	setUsername: function() {
    // when user blur input, set model user attribute as input val.
    // it will trigger change event                        
		this.model.set('username', this.getInputVal('username'));
		// after you can also check uniqueness
	},
	setEmail: function() {
		this.model.set('email', this.getInputVal('email'));
	},
	setMultiple: function() {
		this.model.set('multiple', this.setMultipleVal());
	},
	setMultipleVal: function() {
		var multipleVal = [];
		this.$('[name=multiple]:checked').each(function() {
			multipleVal.push($(this).val());
		});
		return multipleVal;
	},
	setSelect: function() {
		this.model.set('select', this.getInputVal('select'));
	},
	submit: function(e) {
		// prevent form submit
		e.preventDefault();
		
		//save data to server
    //if you don't set url, it will post '/model' or put '/model/model.id'
		this.model.save({
			username: this.getInputVal('username'),
			email: this.getInputVal('email'),
			sex: this.getInputVal('sex'),
			time: this.getInputVal('time'),
			multiple: this.setMultipleVal(),
			select: this.getInputVal('select'),
			textarea: this.getInputVal('textarea')
		}, {
			//url: ''
		});
		
	},
	getInputVal: function(name) {
		return $.trim(this.$('[name=' + name + ']').val());
	}
});
</pre>
### template
<pre>
 &lt;%= value %&gt;...
</pre>
![form](https://f.cloud.github.com/assets/3860758/667671/5db28452-d7f8-11e2-869c-6233047257ce.jpg)