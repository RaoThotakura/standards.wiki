# Creating a binary togglebox
Experiences that involve rendering binary states in a single foundation element like a checkbox are often becoming a common place in today hybrid web model. To accomplish a rich user experience that deals with alternative elements that are part of native platforms is now expected from a web app perspective. So lack of these native controls in HTML 5 specification results in custom developing an equivalent control by achieving the features available in latest CSS 3 specification.  

The binary toggle box is a wrapper on top of the traditional check box. This page describes the basic assets for accomplishing a two state check box that presents the same experience as that of a native spinner control.

## HTML
    <div class="onoffswitch">
	<input type="checkbox" name="onoffswitch" id="onoffswitchId" class="onoffswitch-checkbox jl-screen-reader-only"> 
	<label for="onoffswitchId" class="onoffswitch-label">
		<span class="jl-screen-reader-only">This is a toggle box</span>
		<span class="toggle-label-on">On</span>
		<span class="toggle-label-off">Off</span>
		<span class="onoffswitch-inner"></span>
		<span class="onoffswitch-switch"></span>
	</label>
    </div>