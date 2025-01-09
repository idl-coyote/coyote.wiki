<html>

<body>
    <!--StartFragment-->
    <div id="routine-details"
        style="color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <div class="routine-details details" id="ActiveContour"
            style="border: 1px dotted rgb(192, 192, 192); margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="small categories"
                style="line-height: 1.4; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; color: rgb(56, 72, 6); margin-top: 0px;">
                Graphics, Analysis</p>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour<span class="argument"><span> </span>[,<span> </span><a href="#image" style="text-decoration: none; color: rgb(0, 0, 255);">image</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="#x" style="text-decoration: none; color: rgb(0, 0, 255);">x</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="#y" style="text-decoration: none; color: rgb(0, 0, 255);">y</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="#ALPHA" style="text-decoration: none; color: rgb(0, 0, 255);">ALPHA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#BETA" style="text-decoration: none; color: rgb(0, 0, 255);">BETA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, /<a href="#BLUR" style="text-decoration: none; color: rgb(0, 0, 255);">BLUR</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="#COLOR" style="text-decoration: none; color: rgb(0, 0, 255);">COLOR</a>=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#DELTA_MAX" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MAX</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#DELTA_MIN" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MIN</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#DRAWID" style="text-decoration: none; color: rgb(0, 0, 255);">DRAWID</a>=<span class="var" style="font-style: italic;">long</span>]</span><span class="argument">,<span> </span><a href="#NOTIFY_EVENT" style="text-decoration: none; color: rgb(0, 0, 255);">NOTIFY_EVENT</a>=<span class="var" style="font-style: italic;">NOTIFY_EVENT</span></span><span class="argument"><span> </span>[,<span> </span><a href="#GAMMA" style="text-decoration: none; color: rgb(0, 0, 255);">GAMMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#KAPPA" style="text-decoration: none; color: rgb(0, 0, 255);">KAPPA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#GRADIENTSCALE" style="text-decoration: none; color: rgb(0, 0, 255);">GRADIENTSCALE</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#GVF_ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">GVF_ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#MAX_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MAX_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#MIN_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MIN_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#MU" style="text-decoration: none; color: rgb(0, 0, 255);">MU</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#PALETTE" style="text-decoration: none; color: rgb(0, 0, 255);">PALETTE</a>=<span class="var" style="font-style: italic;">byte</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#SIGMA" style="text-decoration: none; color: rgb(0, 0, 255);">SIGMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#SPATIAL_SCALE" style="text-decoration: none; color: rgb(0, 0, 255);">SPATIAL_SCALE</a>=<span class="var" style="font-style: italic;">double</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="#ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This program allows the user to experiment with a Gradient Vector Flow
                    active contour algorithm, as described by Chenyang Xu and Jerry L. Prince in "Snakes, Shapes, and
                    Gradient Vector Flow" in the March 1998 IEEE Transactions on Image Processing, Vol. 7, No.3.
                    Additional information, including references to research papers, is available via Cheyang
                    Xu's<span> </span><a
                        href="http://iacl.ece.jhu.edu/projects/gvf/"
                        style="text-decoration: none; color: rgb(0, 0, 255);">web page</a>.</p>
                <p style="line-height: 1.4;">Active contours are also described as "snakes", because they writhe and
                    move under the influence of external and internal forces, toward a feature of interest in an image,
                    usually an edge. This program gives the user the opportunity to control both external and internal
                    forces to find an optimal set of active contour parameters. Active contours are most often used with
                    images to find and describe regions of interest.</p>
                <p style="line-height: 1.4;">The<span> </span><a
                        href="http://idlcoyote.com/documents/programs.php"
                        style="text-decoration: none; color: rgb(0, 0, 255);">Coyote Library</a><span> </span>is
                    required to run this program.</p>
                <p style="line-height: 1.4;">This program set can be purchased from the<span> </span><a
                        href="https://rawahranger.com/product-category/pdf-books/"
                        style="text-decoration: none; color: rgb(0, 0, 255);">Coyote Store</a>.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="image" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    image<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The image for which the active contour (snake) will be applied. This
                        argument must be 2D. The user will be asked to select an image file if this argument is not
                        provided.</p>
                </dd>
                <dt id="x" style="color: rgb(135, 30, 49); margin-left: 2em;">x<span> </span><span
                        class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The initial X points of the active contour or snake. Optional. Must be
                        used with Y.</p>
                </dd>
                <dt id="y" style="color: rgb(135, 30, 49); margin-left: 2em;">y<span> </span><span
                        class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The initial Y points of the active contour or snake. Optional. Must be
                        used with X.</p>
                    <p style="line-height: 1.4;"></p>
                </dd>
            </dl>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ALPHA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ALPHA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The elasticity parameter of the active contour. It reflects the
                        contour's ability to stretch along its length.</p>
                </dd>
                <dt id="BETA" style="color: rgb(135, 30, 49); margin-left: 2em;">BETA<span> </span><span
                        class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The rigidity parameter of the active contour. It reflects the contour's
                        ability to bend, as, for example, around corners.</p>
                </dd>
                <dt id="BLUR" style="color: rgb(135, 30, 49); margin-left: 2em;">BLUR<span> </span><span
                        class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=boolean default=1</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to 1 if you want a Gaussian Blur applied to image
                        before processing. Set it to 0 otherwise.</p>
                </dd>
                <dt id="COLOR" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    COLOR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=string default=red</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The name of a color for the snake. See the documentation for cgColor
                        for a list of possible color names.</p>
                </dd>
                <dt id="DELTA_MAX" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MAX<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=5.50</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="DELTA_MIN" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MIN<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="DRAWID" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DRAWID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=long</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The draw widget identifier where the image is displayed. The image
                        CANNOT be displayed in a normal IDL graphics window. The event handler for this draw widget will
                        be changed for snake processing, and then returned to its original state when the Active Contour
                        control panel is destroyed. If this parameter is not supplied or is invalid, the program will
                        create its own display window.</p>
                </dd>
                <dt id="NOTIFY_EVENT" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    NOTIFY_EVENT<span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;"></span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt id="GAMMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GAMMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The viscosity parameter. Larger values make it harder to deform the
                        active contour in space.</p>
                </dd>
                <dt id="KAPPA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    KAPPA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The external force weight.</p>
                </dd>
                <dt id="GRADIENTSCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GRADIENTSCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.75</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A multiplication factor for the gradient calculations.</p>
                </dd>
                <dt id="GVF_ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GVF_ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=integer default=30</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations for calculating the Gradient Vector Flow
                        (GVF).</p>
                </dd>
                <dt id="MAX_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MAX_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum value for scaling the image data for display.</p>
                </dd>
                <dt id="MIN_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MIN_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum value for scaling the image data for display.</p>
                </dd>
                <dt id="MU" style="color: rgb(135, 30, 49); margin-left: 2em;">MU<span> </span><span
                        class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The regularization parameter. This should be set according to the
                        amount of noise in the image. Use a larger value for noisier images.</p>
                </dd>
                <dt id="PALETTE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    PALETTE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=byte</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A 256x3 byte array containing the color table vectors for display of
                        the image.</p>
                </dd>
                <dt id="SIGMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SIGMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The standard deviation or sigma of the Gaussian function used in
                        Gaussian blurring.</p>
                </dd>
                <dt id="SPATIAL_SCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SPATIAL_SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=double</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to a two-element array that specifies the pixel scale
                        in the X and Y directions ([xscale, yscale]). The scale factors are applied when the perimeter
                        and area calculations for the final contour is made. Default is [1.0D, 1.0D].</p>
                    <p style="line-height: 1.4;"></p>
                </dd>
                <dt id="ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=integer default=120</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations to use in calculating the snake positions.</p>
                </dd>
            </dl>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Author information</h3>
            <dl class="attribute small" summary="Routine author information"
                style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <dt style="color: rgb(153, 0, 0); margin-left: 2em;">Author:</dt>
                <dd style="margin: 0.5em 2em 1em 4em;">
                    <p style="line-height: 1.4;">FANNING SOFTWARE CONSULTING:</p>
                    <div style="position: relative;">
                        <div><code class="listing"
                                style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 13.68px; white-space: pre; display: block; margin: 0.75em 0px; padding: 0px 3em 0px 1em; line-height: 1.4em;"><span class="code-output">  David W. Fanning</span>
<span class="code-output">  1645 Sheely Drive</span>
<span class="code-output">  Fort Collins, CO 80526 USA</span>
<span class="code-output">  Phone: 970-221-0438</span>
<span class="code-output">  E-mail: david@idlcoyote.com</span>
<span class="code-output">  Coyote's Guide to IDL Programming: http://www.idlcoyote.com</span>
</code></div>
                    </div>
                    <p style="line-height: 1.4;"></p>
                </dd>
                <dt style="color: rgb(153, 0, 0); margin-left: 2em;">Copyright:</dt>
                <dd style="margin: 0.5em 2em 1em 4em;">
                    <p style="line-height: 1.4;">Copyright (c) 2003-2011, Fanning Software Consulting, Inc.</p>
                </dd>
                <dt style="color: rgb(153, 0, 0); margin-left: 2em;">History:</dt>
                <dd style="margin: 0.5em 2em 1em 4em;">
                    <p style="line-height: 1.4;">Modification History:</p>
                    <div style="position: relative;">
                        <div><code class="listing"
                                style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 13.68px; white-space: pre; display: block; margin: 0.75em 0px; padding: 0px 3em 0px 1em; line-height: 1.4em;"><span class="code-output">  Written by David W. Fanning, 1 December 2003.</span>
<span class="code-output">  Removed the Coyote Library from the ActiveContour distribution. 15 June 2005.</span>
<span class="code-output">  Extensive updates for the latest Coyote Library routines and to make the</span>
<span class="code-output">     program easier to use. 24 Oct 2011. DWF.</span>
</code></div>
                    </div>
                    <p style="line-height: 1.4;"></p>
                </dd>
            </dl>
        </div>
    </div>
    <div id="attributes"
        style="color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <h2 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">File attributes</h2>
        Modification date: | Fri Oct 25 18:07:48 2013
        -- | --
        Lines: | 205
        Docformat: | rst rst

    </div>
    <!--EndFragment-->
</body>

</html>