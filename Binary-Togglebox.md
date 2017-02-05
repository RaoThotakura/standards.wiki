# Creating a binary togglebox
Experiences that involve rendering binary states in a single foundation element like a checkbox are often becoming a common place in today hybrid web model. To accomplish a rich user experience that deals with these kinds of elements that are part of native platforms like iOS, Andriod is now expected from a web app perspective. So lack of the equivalents for these native controls in HTML 5 specification requires to develop a custom solution by leveraging the features available in latest CSS 3 specification.  

The binary toggle box is a enhancer geared toward native mobile control on top of the traditional check box. This page describes the basic assets for accomplishing a two state check box that presents the same experience as that of a native spinner control.

## HTML
    <div class="binaryswitch">
	<input type="checkbox" name="binaryswitch" id="binaryswitchId" class="binaryswitch-checkbox"> 
	<label for="binaryswitchId" class="binaryswitch-label">
		<span class="toggle-label-on">On</span>
		<span class="toggle-label-off">Off</span>
		<span class="binaryswitch-inner"></span>
		<span class="binaryswitch-switch"></span>
	</label>
    </div>

## CSS
	input[type="checkbox"] {
		display:none;
	}
	
	.binaryswitch {
		position: relative;
		width: 70px;
		-webkit-user-select: none;
		-moz-user-select: none;
		-ms-user-select: none; 
	}
	
	.binaryswitch-checkbox:focus + .binaryswitch-label {
		-webkit-box-shadow: 0px 0px 0px 2px #DCD8DB;
		-moz-box-shadow: 0px 0px 0px 2px #DCD8DB;
		box-shadow: 0px 0px 0px 2px #DCD8DB; 
	}
	
	.binaryswitch-label {
		display: block;
		overflow: hidden;
		cursor: pointer;
		border: 2px solid #FFFFFF;
		border-radius: 20px; 
	}
	.binaryswitch-label .binaryswitch-inner {
		display: block;
		width: 200%;
		margin-left: -100%;
		-moz-transition: margin 0.3s ease-in 0s;
		-webkit-transition: margin 0.3s ease-in 0s;
		-o-transition: margin 0.3s ease-in 0s;
		transition: margin 0.3s ease-in 0s; 
	}
	.binaryswitch-label .binaryswitch-inner:before, .binaryswitch-label .binaryswitch-inner:after {
		display: block;
		float: left;
		width: 50%;
		height: 29px;
		padding: 0;
		line-height: 29px;
		font-size: 14px;
		color: white;
		font-family: "Times New Roman";
		-moz-box-sizing: border-box;
		-webkit-box-sizing: border-box;
		box-sizing: border-box; 
	}
	.binaryswitch-label .binaryswitch-inner:before {
		content: "";
		padding-left: 10px;
		background-color: #CCD1D1;
		color: #FFFFFF; 
	}
	.binaryswitch-label .binaryswitch-inner:after {
		content: "";
		padding-right: 10px;
		background-color: #717D7E;
		color: #FFFFFF;
		text-align: right; 
	}
	.binaryswitch-label .toggle-label-on {
		position: absolute;
		top: 8px;
		left: 10px;
		color: #FFFFFF;
		display: none; 
	}
	.binaryswitch-label .toggle-label-off {
		position: absolute;
		top: 8px;
		right: 12px;
		color: #FFFFFF;
		display: block; 
	}
	.binaryswitch-label .onoffswitch-switch {
		display: block;
		width: 25px;
		height: 25px;
		margin: 3px 0px 4.5px 4.5px;
		background: #FFFFFF;
		border-radius: 20px;
		position: absolute;
		top: 0;
		bottom: 0;
		right: 41px;
		-moz-transition: all 0.3s ease-in 0s;
		-webkit-transition: all 0.3s ease-in 0s;
		-o-transition: all 0.3s ease-in 0s;
		transition: all 0.3s ease-in 0s;
		-webkit-box-shadow: 0px 2px 2px 0px rgba(63, 63, 63, 0.5);
		-moz-box-shadow: 0px 2px 2px 0px rgba(63, 63, 63, 0.5);
		box-shadow: 0px 2px 2px 1px rgba(63, 63, 63, 0.5); 
	}
	
	.binaryswitch-checkbox:checked + .binaryswitch-label .binaryswitch-inner {
		margin-left: 0; 
	}
	
	.binaryswitch-checkbox:checked + .binaryswitch-label .toggle-label-on {
		display: block; 
	}
	
	.binaryswitch-checkbox:checked + .binaryswitch-label .toggle-label-off {
		display: none; 
	}
	.binaryswitch-checkbox:checked + .binaryswitch-label .binaryswitch-switch {
		right: 0px;
		margin-right: 4.5px; 
	}
## Javascript

With the markup and presentation rendering a prototype of the control, the needed behavior for the experience is accomplished by adding a suitable javascript logic so that this control is published to the page during the page load time. So if angular specification is underlying behavior technology, then bundling the control as a directive would be appropriate. So that the resulting directive can be plugged into a page where it is needed. Here is the angular directive approach assuming the target page is developed using the Angular framework.

     .directive ('binaryToggleBox', ['$parse', '$compile', function ($parse, $compile) {
	function link(scope, element, attrs) {
	    var inputField = element.find("input");
	    scope.inputId = attrs.id;
	    scope.labelContent = attrs.label;  
	    scope.fnHandler = attrs.handleclick;	 
	    inputField.attr("ng-model", attrs.model);
	    element.removeAttr("id");
	    $compile(element)(scope);
	    inputField = element.find("input");
	    if (angular.isDefined(attrs.handleclick)) {
		var fnClick = $parse(attrs.handleclick);
		inputField.on("click", function() {
		    fnClick(scope, {status: inputField[0].checked ? 'On' : 'Off '})
                    $compile(element)(scope)
		 })
	    }
	}
	var directive =  {
	    link: link,
	    replace: !0,
	    restrict: 'E',
	    templateUrl: 'binarySwitch-view.html',
	    scope: !0
	};
	return directive
    }]);

### A simple use case that consumes this directive by a controller

    "use strict";
    angular.module ('binaryToggleDirective', [])
    .controller('binaryController', ['$scope', '$document',function(scope,document) {	
	var ctrl=this;
	ctrl.vm = {
	    status:''
	};
	ctrl.update = update;
	init();
	function init() {
	  var inputField = document.find("input");
	  inputField[0].checked = false;
	  ctrl.vm.status = inputField[0].checked ? 'On' : 'Off '
	}
	function update(status) {
	    ctrl.vm.status=status;
	}
    }])

  	<body  ng-app="onOffToggleDirective">
  		<div ng-controller="binaryController as ctrl">
			<on-off-check-box handleclick="ctrl.update(status)" model="status" label="Off">
                        </on-off-check-box>
			<div>Checked State : {{ctrl.vm.status}}</div>
  		</div>
  	</body>