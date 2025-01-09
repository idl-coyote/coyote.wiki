<html>

<body>
    <h1 class="basename"
        style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px; font-family: Helvetica, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        Class ActiveContour<span class="file-attributes"
            style="font-size: 22.4px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h1>
    <p class="small categories"
        style="line-height: 1.4; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; color: rgb(56, 72, 6); margin-top: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        Graphics, Analysis</p><br
        style="color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
    <div id="file_comments"
        style="margin-top: 1em; color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
            <p style="line-height: 1.4;">This program allows the user to experiment with a Gradient Vector Flow active
                contour algorithm, as described by Chenyang Xu and Jerry L. Prince in "Snakes, Shapes, and Gradient
                Vector Flow" in the March 1998 IEEE Transactions on Image Processing, Vol. 7, No.3. Additional
                information, including references to research papers, is available via Cheyang Xu's<span> </span><a
                    href="https://web.archive.org/web/20211130040222/http://iacl.ece.jhu.edu/projects/gvf/"
                    style="text-decoration: none; color: rgb(0, 0, 255);">web page</a>.</p>
            <p style="line-height: 1.4;">Active contours are also described as "snakes", because they writhe and move
                under the influence of external and internal forces, toward a feature of interest in an image, usually
                an edge. This program gives the user the opportunity to control both external and internal forces to
                find an optimal set of active contour parameters. Active contours are most often used with images to
                find and describe regions of interest.</p>
            <p style="line-height: 1.4;">The<span> </span><a
                    href="https://web.archive.org/web/20211130040222/http://idlcoyote.com/documents/programs.php"
                    style="text-decoration: none; color: rgb(0, 0, 255);">Coyote Library</a><span> </span>is required to
                run this program.</p>
            <p style="line-height: 1.4;">This program set can be purchased from the<span> </span><a
                    href="https://web.archive.org/web/20211130040222/https://rawahranger.com/product-category/pdf-books/"
                    style="text-decoration: none; color: rgb(0, 0, 255);">Coyote Store</a>.</p>
            <p style="line-height: 1.4;"></p>
        </div>
    </div>
    <div class="class-description"
        style="color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <h2 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Class description for ActiveContour
        </h2>
        <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Inheritance</h3>
        <ul>
            <li style="list-style-type: none;">IDL_OBJECT</li>
        </ul>
        <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Properties</h3>
        <h4 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em; margin-bottom: 0.25em;">Properties
            in ActiveContour</h4>
        <div class="details">
            <dl>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DELTA_MIN<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAW_CREATE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">MU<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GVF_ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DELTA_MAX<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">X<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">Y<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GRADIENTSCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">MIN_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">BLUR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">KAPPA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GAMMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">SPATIAL_SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAWID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">MAX_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">PALETTE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ALPHA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">NOTIFY_EVENT<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">COLOR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">SIGMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DISPLAY_IMAGE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">init</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">IMAGE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">BETA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get
                        set init</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ROI<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">get</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
            </dl>
        </div>
        <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Fields</h3>
        <h4 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em; margin-bottom: 0.25em;">Fields in
            IDL_OBJECT</h4>
        <ul class="fieldslist smaller"
            style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; padding-top: 0px; color: rgb(144, 144, 144);">
            <li style="list-style-type: none; margin-bottom: 0.25em;"><span class="fieldname"
                    style="color: rgb(0, 0, 0);">IDL_OBJECT_BOTTOM</span><span> </span>0LL</li>
            <li style="list-style-type: none; margin-bottom: 0.25em;"><span class="fieldname"
                    style="color: rgb(0, 0, 0);">__OBJ__</span><span> </span>obj_new()</li>
            <li style="list-style-type: none; margin-bottom: 0.25em;"><span class="fieldname"
                    style="color: rgb(0, 0, 0);">IDL_OBJECT_TOP</span><span> </span>0LL</li>
        </ul>
        <h4 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em; margin-bottom: 0.25em;">Fields in
            ActiveContour</h4>
        <div class="details">
            <dl>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DEMO_VERSION<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">APPLYID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">YSNAKE_F<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">XSIZE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAW_CREATE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">MU<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">SIGMAOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GVF_ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">YSIZE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">FORCEWID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">MUOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DMINOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">U<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">V<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ORIGINAL<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GRADIENTWID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GRADIENTSCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">EDGEMAP<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">XSNAKE_F<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAW_EVENTS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">intarr(6)</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">SELECTMAP<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">TLB_YOFFSET<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GAUSSON<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">BLUR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">KAPPA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GAMMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">NPTS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">VALUEID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">SPATIAL_SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">[0.00000000D,
                        0.00000000D]</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GVFITEROBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">MIN_V<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">WID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">XRANGE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">[0.000000,
                        0.000000]</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">XSNAKE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GAUSSOFF<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAW_EH_FUNC<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">''</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">BETAOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">PERIMETERID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DMIN<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">KAPPAOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">INITIALROI<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0B</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAWID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">TLB_XOFFSET<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">PIXMAP<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">PALETTE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">bytarr(256,
                        3)</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">FX<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ALPHA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">FY<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">UNDOID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">YRANGE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">[0.000000,
                        0.000000]</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">YSNAKE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">NOTIFY_EVENT<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">''</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DMAX<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAW_UVALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ITEROBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ROISAVEID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">COLOR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">''</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">SIGMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">CONTROL_TLB<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GAMMAOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">IMAGE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DRAW_EH_PRO<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">''</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">MAX_V<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">AREAID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0L</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">DMAXOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">BETA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">0.000000</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ROI<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">ALPHAOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">UNDO<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">ptr_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt style="color: rgb(135, 30, 49); margin-left: 2em;">GSCALEOBJ<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">obj_new()</span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
            </dl>
        </div>
    </div>
    <h2
        style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em; font-family: Helvetica, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        Author information</h2>
    <dl class="attribute small" summary="File author information"
        style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <dt style="color: rgb(153, 0, 0);">Author</dt>
        <dd style="margin-bottom: 0.35em;">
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
        <dt style="color: rgb(153, 0, 0);">Copyright</dt>
        <dd style="margin-bottom: 0.35em;">
            <p style="line-height: 1.4;">Copyright (c) 2003-2013, Fanning Software Consulting, Inc.</p>
        </dd>
        <dt style="color: rgb(153, 0, 0);">History</dt>
        <dd style="margin-bottom: 0.35em;">
            <p style="line-height: 1.4;">Modification History:</p>
            <div style="position: relative;">
                <div><code class="listing"
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 13.68px; white-space: pre; display: block; margin: 0.75em 0px; padding: 0px 3em 0px 1em; line-height: 1.4em;"><span class="code-output">  Written by David W. Fanning, 1 December 2003.</span>
<span class="code-output">  Removed the Coyote Library from the ActiveContour distribution. 15 June 2005.</span>
<span class="code-output">  Extensive updates for the latest Coyote Library routines and to make the</span>
<span class="code-output">     program easier to use. 24 Oct 2011. DWF.</span>
<span class="code-output">  When an initial ROI was being specified (via X and Y parameters to INIT method),</span>
<span class="code-output">     the ROI was not being drawn properly. Fixed. Now assume initial ROI values are</span>
<span class="code-output">     in image pixel coordinates. 13 October 2013. DWF.</span>
</code></div>
            </div>
            <p style="line-height: 1.4;"></p>
        </dd>
    </dl>
    <div
        style="color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <h2 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Routines</h2>
        <dl class="routine-summary">
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ArcSample"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::ArcSample<span class="argument">, x_in</span><span class="argument">, y_in</span><span class="argument"><span> </span>[, x_out]</span><span class="argument"><span> </span>[, y_out]</span><span class="argument"><span> </span>[, PHASE=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, POINTS=<span class="var" style="font-style: italic;">integer</span>]</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure takes a closed curve in X and Y and re-samples it in equal
                    arc lengths.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ApplyGVFSnake"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::ApplyGVFSnake(<span class="argument"><span> </span>[/Cancel]</span><span class="argument"><span> </span>[, /NOBLINK]</span>)</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This function runs the GVF Active Contour code to completion.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ClearWindow"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::ClearWindow</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure clears the display window and gets it ready for drawing a
                    contour.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Contrast_Stretch"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Contrast_Stretch<span class="argument">, info</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure receives stretch information from cgStretch when the image
                    changes or is stretched.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Controls"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Controls</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure displays the active contour control panel.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::DestroyControls"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::DestroyControls</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure destroys the active contour control panel.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Draw_Widget_Events"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Draw_Widget_Events<span class="argument">, event</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This event handler handles all events from the draw widget.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Edgemap"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Edgemap</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This method calculates the edgemap for the object image.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Event_Handler"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Event_Handler<span class="argument">, event</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This event handler is the main event handler for the program.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GaussianBlur"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::GaussianBlur(<span class="argument">image</span><span class="argument"><span> </span>[, Scale=<span class="var" style="font-style: italic;">float</span>]</span>)</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This function applies a Gaussian filter function to the image.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::GetProperty<span class="argument"><span> </span>[, ALPHA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, BETA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, /BLUR]</span><span class="argument"><span> </span>[, COLOR=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[, DELTA_MAX=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, DELTA_MIN=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument">, DRAW_CREATE=<span class="var" style="font-style: italic;">DRAW_CREATE</span></span><span class="argument"><span> </span>[, DRAWID=<span class="var" style="font-style: italic;">long</span>]</span><span class="argument"><span> </span>[, NOTIFY_EVENT=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[, GAMMA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument">, IMAGE=<span class="var" style="font-style: italic;">IMAGE</span></span><span class="argument"><span> </span>[, ITERATIONS=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[, KAPPA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, GRADIENTSCALE=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, GVF_ITERATIONS=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[, MAX_VALUE=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[, MIN_VALUE=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[, MU=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, PALETTE=<span class="var" style="font-style: italic;">byte</span>]</span><span class="argument"><span> </span>[, ROI=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, SCALE=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, SIGMA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, SPATIAL_SCALE=<span class="var" style="font-style: italic;">double</span>]</span><span class="argument"><span> </span>[, X=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, Y=<span class="var" style="font-style: italic;">float</span>]</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This method allows the user to get various properties of the object.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Gradient"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::Gradient(<span class="argument">image</span><span class="argument"><span> </span>[, direction]</span>)</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This function calculates and returns the gradient of an image.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Laplacian"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::Laplacian(<span class="argument">image</span>)</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This function applies and returns the Laplacian filtered image.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ResetDisplay"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::ResetDisplay</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure resets the display window to its original condition.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SendEvent"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::SendEvent<span class="argument"><span> </span>[, DATA=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[, TYPE=<span class="var" style="font-style: italic;">string</span>]</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure sends an event to the specified event handler.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetDisplay"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::SetDisplay</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This procedure sets up the display window to respond to active contour
                    events.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::SetProperty<span class="argument"><span> </span>[, ALPHA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, BETA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, /BLUR]</span><span class="argument"><span> </span>[, COLOR=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[, DELTA_MAX=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, DELTA_MIN=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, DRAWID=<span class="var" style="font-style: italic;">long</span>]</span><span class="argument"><span> </span>[, NOTIFY_EVENT=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[, GAMMA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, IMAGE=<span class="var" style="font-style: italic;">IMAGE</span>]</span><span class="argument"><span> </span>[, ITERATIONS=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[, KAPPA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, GRADIENTSCALE=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, GVF_ITERATIONS=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[, MAX_VALUE=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[, MIN_VALUE=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[, MU=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, PALETTE=<span class="var" style="font-style: italic;">byte</span>]</span><span class="argument"><span> </span>[, SIGMA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, SPATIAL_SCALE=<span class="var" style="font-style: italic;">double</span>]</span><span class="argument"><span> </span>[, X=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, Y=<span class="var" style="font-style: italic;">float</span>]</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This method allows the user to set various properties of the object.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SnakeDeform"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::SnakeDeform(<span class="argument">x</span><span class="argument">, y</span>)</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This function deforms the snake according to the pressures applied by the
                    parameters.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SnakeInterpolate"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::SnakeInterpolate(<span class="argument">pts</span>)</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This function interpolates the snake adaptively.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Threshold"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Threshold<span class="argument">, min_t</span><span class="argument">, max_t</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This methods updates the thresholded image.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::UpdateImage"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::UpdateImage</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This methods updates the image on the display</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::UpdateParameters"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::UpdateParameters</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This methods reads the parameters from the controls panel, if there is one.
                </p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::CLEANUP"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::CLEANUP</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This is the clean-up routine for the object.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::INIT(<span class="argument"><span> </span>[image]</span><span class="argument"><span> </span>[, x]</span><span class="argument"><span> </span>[, y]</span><span class="argument"><span> </span>[, ALPHA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, BETA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, /BLUR]</span><span class="argument"><span> </span>[, COLOR=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[, DELTA_MAX=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, DELTA_MIN=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument">, DISPLAY_IMAGE=<span class="var" style="font-style: italic;">DISPLAY_IMAGE</span></span><span class="argument"><span> </span>[, DRAWID=<span class="var" style="font-style: italic;">long</span>]</span><span class="argument"><span> </span>[, GAMMA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, GRADIENTSCALE=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, GVF_ITERATIONS=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[, ITERATIONS=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[, KAPPA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, MAX_VALUE=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[, MIN_VALUE=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[, NOTIFY_EVENT=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[, MU=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, PALETTE=<span class="var" style="font-style: italic;">byte</span>]</span><span class="argument"><span> </span>[, SIGMA=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, SPATIAL_SCALE=<span class="var" style="font-style: italic;">double</span>]</span>)</code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This program allows the user to experiment with a Gradient Vector Flow
                    active contour algorithm, as described by Chenyang Xu and Jerry L.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour_ControlsCleanup"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour_ControlsCleanup<span class="argument">, controlTLB</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">When the Controls TLB dies, we come here to clean up.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour_WidgetEvents"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour_WidgetEvents<span class="argument">, event</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">All widget events come through here first, where they are routed to the
                    appropriate event handler method.</p>
            </dd>
            <dt class="syntax" style="margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em; margin-bottom: 0.25em;">
                <a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour__Define"
                    style="text-decoration: none; color: rgb(0, 0, 255);"><code
                        style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour__Define<span class="argument"><span> </span>[, class]</span></code></a>
            </dt>
            <dd class="small"
                style="margin-bottom: 0.5em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px; margin-left: 2em;">
                <p style="line-height: 1.4;">This is the class definition module.</p>
            </dd>
        </dl>
    </div>
    <div id="routine-details"
        style="color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <h2 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Routine details</h2>
        <div class="routine-details details" id="ActiveContour::ArcSample"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ArcSample<span
                    class="routine-attributes"ActiveContour::
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::ArcSample<span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ArcSample:p:x_in" style="text-decoration: none; color: rgb(0, 0, 255);">x_in</a></span><span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ArcSample:p:y_in" style="text-decoration: none; color: rgb(0, 0, 255);">y_in</a></span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ArcSample:p:x_out" style="text-decoration: none; color: rgb(0, 0, 255);">x_out</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ArcSample:p:y_out" style="text-decoration: none; color: rgb(0, 0, 255);">y_out</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ArcSample:k:PHASE" style="text-decoration: none; color: rgb(0, 0, 255);">PHASE</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ArcSample:k:POINTS" style="text-decoration: none; color: rgb(0, 0, 255);">POINTS</a>=<span class="var" style="font-style: italic;">integer</span>]</span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure takes a closed curve in X and Y and re-samples it in equal
                    arc lengths. The purpose is to have a curve with approximately equally-spaced intervals along its
                    length. This is essential for getting a good fit with the ActiveContour algorithm.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::ArcSample:p:x_in" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    x_in<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=vector</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The X locations of the input curve.</p>
                </dd>
                <dt id="ActiveContour::ArcSample:p:y_in" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    y_in<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=vector</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The Y locations of the input curve.</p>
                </dd>
                <dt id="ActiveContour::ArcSample:p:x_out" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    x_out<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=vector</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The X locations of the output curve.</p>
                </dd>
                <dt id="ActiveContour::ArcSample:p:y_out" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    y_out<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=vector</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The Y locations of the output curve.</p>
                    <p style="line-height: 1.4;"></p>
                </dd>
            </dl>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ActiveContour::ArcSample:k:PHASE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    PHASE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A parameter that takes the phase of the curve into account. Its value
                        should be between 0.0 and 1.0 and is confined to be so.</p>
                </dd>
                <dt id="ActiveContour::ArcSample:k:POINTS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    POINTS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=integer default=50</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of points in the output curve.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::ApplyGVFSnake"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::ApplyGVFSnake<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::ApplyGVFSnake(<span class="argument"><span> </span>[/<a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ApplyGVFSnake:k:Cancel" style="text-decoration: none; color: rgb(0, 0, 255);">Cancel</a>]</span><span class="argument"><span> </span>[, /<a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::ApplyGVFSnake:k:NOBLINK" style="text-decoration: none; color: rgb(0, 0, 255);">NOBLINK</a>]</span>)</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This function runs the GVF Active Contour code to completion.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Return value</h3>
            <div class="small" style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">Returns a structure containing the active contour results. A value is only
                    returned if the program is not running in demo mode:</p>
                <div style="position: relative;">
                    <div><code class="listing"
                            style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 13.68px; white-space: pre; display: block; margin: 0.75em 0px; padding: 0px 3em 0px 1em; line-height: 1.4em;"></code>
                    </div>
                </div>retValue = {NPTS:N_Elements(x), X:x, Y:y, $ PERIMETER:perimeter, AREA:area, $
                VALUES:(*self.original)[Round(x),Round(y)]}<p style="line-height: 1.4;"></p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ActiveContour::ApplyGVFSnake:k:Cancel" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    Cancel<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=boolean default=0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">On exit, this value will be set to 1 if the user cancelled the active
                        contour operation.</p>
                </dd>
                <dt id="ActiveContour::ApplyGVFSnake:k:NOBLINK" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    NOBLINK<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=boolean default=0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Normally, the final contour is blinked with the starting contour as an
                        indication the active contouring is completed. Setting this keyword will inhibit this blinking
                        operation.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::ClearWindow"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::ClearWindow<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::ClearWindow</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure clears the display window and gets it ready for drawing a
                    contour.</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::Contrast_Stretch"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Contrast_Stretch<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Contrast_Stretch<span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Contrast_Stretch:p:info" style="text-decoration: none; color: rgb(0, 0, 255);">info</a></span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure receives stretch information from cgStretch when the image
                    changes or is stretched. The image and stretch parameters are updated in the object.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::Contrast_Stretch:p:info" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    info<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=structure</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The info structure returned from cgStretch when the image is stretched
                        there.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::Controls"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Controls<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Controls</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure displays the active contour control panel.</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::DestroyControls"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::DestroyControls<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::DestroyControls</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure destroys the active contour control panel.</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::Draw_Widget_Events"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Draw_Widget_Events<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Draw_Widget_Events<span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Draw_Widget_Events:p:event" style="text-decoration: none; color: rgb(0, 0, 255);">event</a></span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This event handler handles all events from the draw widget.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::Draw_Widget_Events:p:event" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    event<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=structure</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The event structure passed by the window manager to this program when
                        called. The events handled here are passed to the program from the draw widget.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::Edgemap"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Edgemap<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Edgemap</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This method calculates the edgemap for the object image. The edgemap is
                    stored in the pointer self.edgemap.</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::Event_Handler"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Event_Handler<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Event_Handler<span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Event_Handler:p:event" style="text-decoration: none; color: rgb(0, 0, 255);">event</a></span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This event handler is the main event handler for the program. It handles
                    everything but draw widget events.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::Event_Handler:p:event" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    event<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=structure</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The event structure passed by the window manager to this program when
                        called.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::GaussianBlur"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::GaussianBlur<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::GaussianBlur(<span class="argument"><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GaussianBlur:p:image" style="text-decoration: none; color: rgb(0, 0, 255);">image</a></span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GaussianBlur:k:Scale" style="text-decoration: none; color: rgb(0, 0, 255);">Scale</a>=<span class="var" style="font-style: italic;">float</span>]</span>)</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This function applies a Gaussian filter function to the image.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Return value</h3>
            <div class="small" style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">Returns a blurred image.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::GaussianBlur:p:image" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    image<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The image to be blurred.</p>
                    <p style="line-height: 1.4;"></p>
                </dd>
            </dl>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ActiveContour::GaussianBlur:k:Scale" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    Scale<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A scale factor that is multiplied to the Gaussian mask.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::GetProperty"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::GetProperty<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::GetProperty<span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:ALPHA" style="text-decoration: none; color: rgb(0, 0, 255);">ALPHA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:BETA" style="text-decoration: none; color: rgb(0, 0, 255);">BETA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, /<a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:BLUR" style="text-decoration: none; color: rgb(0, 0, 255);">BLUR</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:COLOR" style="text-decoration: none; color: rgb(0, 0, 255);">COLOR</a>=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:DELTA_MAX" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MAX</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:DELTA_MIN" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MIN</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:DRAW_CREATE" style="text-decoration: none; color: rgb(0, 0, 255);">DRAW_CREATE</a>=<span class="var" style="font-style: italic;">DRAW_CREATE</span></span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:DRAWID" style="text-decoration: none; color: rgb(0, 0, 255);">DRAWID</a>=<span class="var" style="font-style: italic;">long</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:NOTIFY_EVENT" style="text-decoration: none; color: rgb(0, 0, 255);">NOTIFY_EVENT</a>=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:GAMMA" style="text-decoration: none; color: rgb(0, 0, 255);">GAMMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:IMAGE" style="text-decoration: none; color: rgb(0, 0, 255);">IMAGE</a>=<span class="var" style="font-style: italic;">IMAGE</span></span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:KAPPA" style="text-decoration: none; color: rgb(0, 0, 255);">KAPPA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:GRADIENTSCALE" style="text-decoration: none; color: rgb(0, 0, 255);">GRADIENTSCALE</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:GVF_ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">GVF_ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:MAX_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MAX_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:MIN_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MIN_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:MU" style="text-decoration: none; color: rgb(0, 0, 255);">MU</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:PALETTE" style="text-decoration: none; color: rgb(0, 0, 255);">PALETTE</a>=<span class="var" style="font-style: italic;">byte</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:ROI" style="text-decoration: none; color: rgb(0, 0, 255);">ROI</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:SCALE" style="text-decoration: none; color: rgb(0, 0, 255);">SCALE</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:SIGMA" style="text-decoration: none; color: rgb(0, 0, 255);">SIGMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:SPATIAL_SCALE" style="text-decoration: none; color: rgb(0, 0, 255);">SPATIAL_SCALE</a>=<span class="var" style="font-style: italic;">double</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:X" style="text-decoration: none; color: rgb(0, 0, 255);">X</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::GetProperty:k:Y" style="text-decoration: none; color: rgb(0, 0, 255);">Y</a>=<span class="var" style="font-style: italic;">float</span>]</span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This method allows the user to get various properties of the object. In
                    general, the same keywords that are used for the INIT method can be used here.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ActiveContour::GetProperty:k:ALPHA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ALPHA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The elasticity parameter of the active contour. It reflects the
                        contour's ability to stretch along its length.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:BETA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    BETA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The rigidity parameter of the active contour. It reflects the contour's
                        ability to bend, as, for example, around corners.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:BLUR" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    BLUR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=boolean default=1</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to 1 if you want a Gaussian Blur applied to image
                        before processing. Set it to 0 otherwise.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:COLOR" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    COLOR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=string default=red</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The name of a color for the snake. See the documentation for cgColor
                        for a list of possible color names.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:DELTA_MAX" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MAX<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=5.50</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:DELTA_MIN" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MIN<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:DRAW_CREATE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DRAW_CREATE<span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;"></span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt id="ActiveContour::GetProperty:k:DRAWID" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DRAWID<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=long</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The draw widget identifier where the image is displayed. The image
                        CANNOT be displayed in a normal IDL graphics window. The event handler for this draw widget will
                        be changed for snake processing, and then returned to its original state when the Active Contour
                        control panel is destroyed. If this parameter is not supplied or is invalid, the program will
                        create its own display window.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:NOTIFY_EVENT" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    NOTIFY_EVENT<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=string</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The name of an event handler that should be called when users interact
                        with the object.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:GAMMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GAMMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The viscosity parameter. Larger values make it harder to deform the
                        active contour in space.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:IMAGE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    IMAGE<span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;"></span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt id="ActiveContour::GetProperty:k:ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=integer default=120</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations to use in calculating the snake positions.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:KAPPA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    KAPPA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=1.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The external force weight.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:GRADIENTSCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GRADIENTSCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=1.75</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A multiplication factor for the gradient calculations.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:GVF_ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GVF_ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=integer default=30</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations for calculating the Gradient Vector Flow
                        (GVF).</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:MAX_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MAX_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum value for scaling the image data for display.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:MIN_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MIN_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum value for scaling the image data for display.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:MU" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MU<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The regularization parameter. This should be set according to the
                        amount of noise in the image. Use a larger value for noisier images.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:PALETTE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    PALETTE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=byte</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A 256x3 byte array containing the color table vectors for display of
                        the image.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:ROI" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ROI<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The final contour, stored as an IDLanROI object. Not available in the
                        demo version of the program.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:SCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to a scaling factor for the image. This keyword is set
                        automatically according to the size of the input image, unless specified explicitly. Scaling
                        only applies when the program creates it own image display window (i.e., the DRAWID keyword is
                        not used).</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:SIGMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SIGMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The standard deviation or sigma of the Gaussian function used in
                        Gaussian blurring.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:SPATIAL_SCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SPATIAL_SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=double default=1.0D</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to a two-element array that specifies the pixel scale
                        in the X and Y directions ([xscale, yscale]). The scale factors are applied when the perimeter
                        and area calculations for the final contour is made. Default is [1.0D, 1.0D].</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:X" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    X<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The X points of the current active contour or snake.</p>
                </dd>
                <dt id="ActiveContour::GetProperty:k:Y" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    Y<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The Y points of the current active contour or snake</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::Gradient"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Gradient<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::Gradient(<span class="argument"><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Gradient:p:image" style="text-decoration: none; color: rgb(0, 0, 255);">image</a></span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Gradient:p:direction" style="text-decoration: none; color: rgb(0, 0, 255);">direction</a>]</span>)</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This function calculates and returns the gradient of an image.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Return value</h3>
            <div class="small" style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">Returns the gradient image.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::Gradient:p:image" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    image<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The image for which the gradient is to be calculated.</p>
                </dd>
                <dt id="ActiveContour::Gradient:p:direction" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    direction<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=boolean default=0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The direction the gradient is to be applied. 0 indicates the X
                        direction and 1 indicates the Y direction.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::Laplacian"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Laplacian<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::Laplacian(<span class="argument"><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Laplacian:p:image" style="text-decoration: none; color: rgb(0, 0, 255);">image</a></span>)</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This function applies and returns the Laplacian filtered image.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Return value</h3>
            <div class="small" style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">Returns the Laplacian image.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::Laplacian:p:image" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    image<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The image for which the Laplacian filter is to be applied.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::ResetDisplay"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::ResetDisplay<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::ResetDisplay</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure resets the display window to its original condition.</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::SendEvent"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::SendEvent<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::SendEvent<span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SendEvent:k:DATA" style="text-decoration: none; color: rgb(0, 0, 255);">DATA</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SendEvent:k:TYPE" style="text-decoration: none; color: rgb(0, 0, 255);">TYPE</a>=<span class="var" style="font-style: italic;">string</span>]</span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure sends an event to the specified event handler.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ActiveContour::SendEvent:k:DATA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DATA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to an IDL variable that will be sent as the "data"
                        along with the event.</p>
                </dd>
                <dt id="ActiveContour::SendEvent:k:TYPE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    TYPE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=string default=POINTS_COLLECTED</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The type of event to send.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::SetDisplay"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::SetDisplay<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::SetDisplay</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This procedure sets up the display window to respond to active contour
                    events.</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::SetProperty"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::SetProperty<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::SetProperty<span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:ALPHA" style="text-decoration: none; color: rgb(0, 0, 255);">ALPHA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:BETA" style="text-decoration: none; color: rgb(0, 0, 255);">BETA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, /<a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:BLUR" style="text-decoration: none; color: rgb(0, 0, 255);">BLUR</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:COLOR" style="text-decoration: none; color: rgb(0, 0, 255);">COLOR</a>=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:DELTA_MAX" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MAX</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:DELTA_MIN" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MIN</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:DRAWID" style="text-decoration: none; color: rgb(0, 0, 255);">DRAWID</a>=<span class="var" style="font-style: italic;">long</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:NOTIFY_EVENT" style="text-decoration: none; color: rgb(0, 0, 255);">NOTIFY_EVENT</a>=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:GAMMA" style="text-decoration: none; color: rgb(0, 0, 255);">GAMMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:IMAGE" style="text-decoration: none; color: rgb(0, 0, 255);">IMAGE</a>=<span class="var" style="font-style: italic;">IMAGE</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:KAPPA" style="text-decoration: none; color: rgb(0, 0, 255);">KAPPA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:GRADIENTSCALE" style="text-decoration: none; color: rgb(0, 0, 255);">GRADIENTSCALE</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:GVF_ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">GVF_ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:MAX_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MAX_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:MIN_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MIN_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:MU" style="text-decoration: none; color: rgb(0, 0, 255);">MU</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:PALETTE" style="text-decoration: none; color: rgb(0, 0, 255);">PALETTE</a>=<span class="var" style="font-style: italic;">byte</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:SIGMA" style="text-decoration: none; color: rgb(0, 0, 255);">SIGMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:SPATIAL_SCALE" style="text-decoration: none; color: rgb(0, 0, 255);">SPATIAL_SCALE</a>=<span class="var" style="font-style: italic;">double</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:X" style="text-decoration: none; color: rgb(0, 0, 255);">X</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SetProperty:k:Y" style="text-decoration: none; color: rgb(0, 0, 255);">Y</a>=<span class="var" style="font-style: italic;">float</span>]</span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This method allows the user to set various properties of the object. In
                    general, the same keywords that are used for the INIT method can be used here.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ActiveContour::SetProperty:k:ALPHA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ALPHA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The elasticity parameter of the active contour. It reflects the
                        contour's ability to stretch along its length.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:BETA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    BETA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The rigidity parameter of the active contour. It reflects the contour's
                        ability to bend, as, for example, around corners.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:BLUR" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    BLUR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=boolean default=1</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to 1 if you want a Gaussian Blur applied to image
                        before processing. Set it to 0 otherwise.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:COLOR" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    COLOR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=string default=red</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The name of a color for the snake. See the documentation for cgColor
                        for a list of possible color names.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:DELTA_MAX" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MAX<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=5.50</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:DELTA_MIN" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MIN<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:DRAWID" style="color: rgb(135, 30, 49); margin-left: 2em;">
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
                <dt id="ActiveContour::SetProperty:k:NOTIFY_EVENT" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    NOTIFY_EVENT<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=string</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The name of an event handler that should be called when users interact
                        with the object.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:GAMMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GAMMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The viscosity parameter. Larger values make it harder to deform the
                        active contour in space.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:IMAGE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    IMAGE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A 2D image array.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=integer default=120</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations to use in calculating the snake positions.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:KAPPA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    KAPPA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The external force weight.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:GRADIENTSCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GRADIENTSCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.75</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A multiplication factor for the gradient calculations.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:GVF_ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GVF_ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=integer default=30</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations for calculating the Gradient Vector Flow
                        (GVF).</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:MAX_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MAX_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum value for scaling the image data for display.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:MIN_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MIN_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum value for scaling the image data for display.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:MU" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MU<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The regularization parameter. This should be set according to the
                        amount of noise in the image. Use a larger value for noisier images.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:PALETTE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    PALETTE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=byte</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A 256x3 byte array containing the color table vectors for display of
                        the image.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:SIGMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SIGMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The standard deviation or sigma of the Gaussian function used in
                        Gaussian blurring.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:SPATIAL_SCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SPATIAL_SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=double default=1.0D</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to a two-element array that specifies the pixel scale
                        in the X and Y directions ([xscale, yscale]). The scale factors are applied when the perimeter
                        and area calculations for the final contour is made. Default is [1.0D, 1.0D].</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:X" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    X<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The initial X points of the active contour or snake. Optional. Must be
                        used with Y.</p>
                </dd>
                <dt id="ActiveContour::SetProperty:k:Y" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    Y<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The initial Y points of the active contour or snake. Optional. Must be
                        used with X.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::SnakeDeform"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::SnakeDeform<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::SnakeDeform(<span class="argument"><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SnakeDeform:p:x" style="text-decoration: none; color: rgb(0, 0, 255);">x</a></span><span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SnakeDeform:p:y" style="text-decoration: none; color: rgb(0, 0, 255);">y</a></span>)</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This function deforms the snake according to the pressures applied by the
                    parameters. The method was adapted for IDL from Xu and Prince's MatLab program for Active
                    Contouring, available on their web page: http://iacl.ece.jhu.edu/projects/gvf/.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Return value</h3>
            <div class="small" style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">Returns an [n,2] array of deformed data points.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::SnakeDeform:p:x" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    x<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The X points of the current snake.</p>
                </dd>
                <dt id="ActiveContour::SnakeDeform:p:y" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    y<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The Y points of the current snake.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::SnakeInterpolate"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::SnakeInterpolate<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::SnakeInterpolate(<span class="argument"><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::SnakeInterpolate:p:pts" style="text-decoration: none; color: rgb(0, 0, 255);">pts</a></span>)</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This function interpolates the snake adaptively. If the distance between
                    two adjacent points is greater than self.dmax, then a point is inserted between them. If the
                    distance between two adjacent points is less than self.dmin, then either point i or point i+1 is
                    removed.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Return value</h3>
            <div class="small" style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">Returns an [n,2] array of interpolated data points.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::SnakeInterpolate:p:pts" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    pts<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">An [n,2] array containing the current active contour points.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::Threshold"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::Threshold<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::Threshold<span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Threshold:p:min_t" style="text-decoration: none; color: rgb(0, 0, 255);">min_t</a></span><span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::Threshold:p:max_t" style="text-decoration: none; color: rgb(0, 0, 255);">max_t</a></span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This methods updates the thresholded image.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::Threshold:p:min_t" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    min_t<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum threshold value.</p>
                </dd>
                <dt id="ActiveContour::Threshold:p:max_t" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    max_t<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum threshold value.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour::UpdateImage"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::UpdateImage<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::UpdateImage</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This methods updates the image on the display</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::UpdateParameters"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::UpdateParameters<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::UpdateParameters</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This methods reads the parameters from the controls panel, if there is one.
                </p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::CLEANUP"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::CLEANUP<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour::CLEANUP</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This is the clean-up routine for the object. Anything that may leak memory
                    is cleaned up or destroyed here.</p>
            </div>
        </div>
        <div class="routine-details details" id="ActiveContour::INIT"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour::INIT<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;"><span class="var" style="font-style: italic;">result</span><span> </span>= ActiveContour::INIT(<span class="argument"><span> </span>[<a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:p:image" style="text-decoration: none; color: rgb(0, 0, 255);">image</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:p:x" style="text-decoration: none; color: rgb(0, 0, 255);">x</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:p:y" style="text-decoration: none; color: rgb(0, 0, 255);">y</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:ALPHA" style="text-decoration: none; color: rgb(0, 0, 255);">ALPHA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:BETA" style="text-decoration: none; color: rgb(0, 0, 255);">BETA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[, /<a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:BLUR" style="text-decoration: none; color: rgb(0, 0, 255);">BLUR</a>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:COLOR" style="text-decoration: none; color: rgb(0, 0, 255);">COLOR</a>=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:DELTA_MAX" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MAX</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:DELTA_MIN" style="text-decoration: none; color: rgb(0, 0, 255);">DELTA_MIN</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:DISPLAY_IMAGE" style="text-decoration: none; color: rgb(0, 0, 255);">DISPLAY_IMAGE</a>=<span class="var" style="font-style: italic;">DISPLAY_IMAGE</span></span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:DRAWID" style="text-decoration: none; color: rgb(0, 0, 255);">DRAWID</a>=<span class="var" style="font-style: italic;">long</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:GAMMA" style="text-decoration: none; color: rgb(0, 0, 255);">GAMMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:GRADIENTSCALE" style="text-decoration: none; color: rgb(0, 0, 255);">GRADIENTSCALE</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:GVF_ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">GVF_ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:ITERATIONS" style="text-decoration: none; color: rgb(0, 0, 255);">ITERATIONS</a>=<span class="var" style="font-style: italic;">integer</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:KAPPA" style="text-decoration: none; color: rgb(0, 0, 255);">KAPPA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:MAX_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MAX_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:MIN_VALUE" style="text-decoration: none; color: rgb(0, 0, 255);">MIN_VALUE</a>=<span class="var" style="font-style: italic;">varies</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:NOTIFY_EVENT" style="text-decoration: none; color: rgb(0, 0, 255);">NOTIFY_EVENT</a>=<span class="var" style="font-style: italic;">string</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:MU" style="text-decoration: none; color: rgb(0, 0, 255);">MU</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:PALETTE" style="text-decoration: none; color: rgb(0, 0, 255);">PALETTE</a>=<span class="var" style="font-style: italic;">byte</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:SIGMA" style="text-decoration: none; color: rgb(0, 0, 255);">SIGMA</a>=<span class="var" style="font-style: italic;">float</span>]</span><span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour::INIT:k:SPATIAL_SCALE" style="text-decoration: none; color: rgb(0, 0, 255);">SPATIAL_SCALE</a>=<span class="var" style="font-style: italic;">double</span>]</span>)</code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This program allows the user to experiment with a Gradient Vector Flow
                    active contour algorithm, as described by Chenyang Xu and Jerry L. Prince in "Snakes, Shapes, and
                    Gradient Vector Flow" in the March 1998 IEEE Transactions on Image Processing, Vol. 7, No.3.
                    Additional information, including references to research papers, is available via Cheyang Xu's web
                    page: http://iacl.ece.jhu.edu/projects/gvf/.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour::INIT:p:image" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    image<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The image for which the active contour (snake) will be applied. This
                        argument must be 2D. The user will be asked to select an image file if this argument is not
                        provided.</p>
                </dd>
                <dt id="ActiveContour::INIT:p:x" style="color: rgb(135, 30, 49); margin-left: 2em;">x<span> </span><span
                        class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The initial X points of the active contour or snake. Optional. Must be
                        used with Y. Assume values are pixel locations within image.</p>
                </dd>
                <dt id="ActiveContour::INIT:p:y" style="color: rgb(135, 30, 49); margin-left: 2em;">y<span> </span><span
                        class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The initial Y points of the active contour or snake. Optional. Must be
                        used with X. Assume values are pixel locations within image.</p>
                    <p style="line-height: 1.4;"></p>
                </dd>
            </dl>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Keywords</h3>
            <dl>
                <dt id="ActiveContour::INIT:k:ALPHA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ALPHA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The elasticity parameter of the active contour. It reflects the
                        contour's ability to stretch along its length.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:BETA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    BETA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The rigidity parameter of the active contour. It reflects the contour's
                        ability to bend, as, for example, around corners.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:BLUR" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    BLUR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=boolean default=1</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to 1 if you want a Gaussian Blur applied to image
                        before processing. Set it to 0 otherwise.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:COLOR" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    COLOR<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=string default=red</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The name of a color for the snake. See the documentation for cgColor
                        for a list of possible color names.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:DELTA_MAX" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MAX<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=5.50</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:DELTA_MIN" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DELTA_MIN<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum pixel distance for adaptive interpolation.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:DISPLAY_IMAGE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    DISPLAY_IMAGE<span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;"></span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
                <dt id="ActiveContour::INIT:k:DRAWID" style="color: rgb(135, 30, 49); margin-left: 2em;">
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
                <dt id="ActiveContour::INIT:k:GAMMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GAMMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The viscosity parameter. Larger values make it harder to deform the
                        active contour in space.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:GRADIENTSCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GRADIENTSCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.75</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A multiplication factor for the gradient calculations.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:GVF_ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    GVF_ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=integer default=30</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations for calculating the Gradient Vector Flow
                        (GVF).</p>
                </dd>
                <dt id="ActiveContour::INIT:k:ITERATIONS" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    ITERATIONS<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=integer default=120</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The number of iterations to use in calculating the snake positions.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:KAPPA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    KAPPA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.25</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The external force weight.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:MAX_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MAX_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The maximum value for scaling the image data for display.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:MIN_VALUE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MIN_VALUE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=varies</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The minimum value for scaling the image data for display.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:NOTIFY_EVENT" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    NOTIFY_EVENT<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=string</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The name of an event handler that should be called when users interact
                        with the object. Events are sent when the initial contour points are selected, and when the
                        active contour controls are destroyed. The event structure is an anonymous structure defined
                        like this:</p>
                    <p style="line-height: 1.4;">event = {ID: 0L, TOP: 0L, HANDLER: 0L, TYPE: "", DATA: roiStruct)</p>
                    <p style="line-height: 1.4;">Where ID is the identifier of the draw widget where the initial contour
                        is drawn, TOP is the widget at the top of that draw widget's hierarchy, HANDLER is filled out by
                        the window manager, TYPE is set to "POINTS_COLLECTED", "CONTROLS_KILLED" or "ROI_COMPLETED" to
                        indicate the type of event. DATA is only available if the TYPE is ROI_COMPLETED. DATA will be a
                        structure that is identical to the structure returned from the ApplyGVFSnake method:</p>
                    <p style="line-height: 1.4;">roiStruct = { NPTS:N_Elements(x), X:x, Y:x, $ PERIMETER:perimeter,
                        AREA:area, $ VALUES:(*self.original)[x,y]}</p>
                    <p style="line-height: 1.4;">The X and Y fields are set to the floating point pixel locations of the
                        ROI in the image device coordinate system. The perimeter and area are given in terms of the
                        total pixels inside the ROI, multiplyed by the SPATIAL_SCALE factors. The VALUES field contains
                        the original image values at the locations specified in X and Y. NPTS, of course, contains the
                        number of points in the ROI.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:MU" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    MU<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=0.10</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The regularization parameter. This should be set according to the
                        amount of noise in the image. Use a larger value for noisier images.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:PALETTE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    PALETTE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=byte</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">A 256x3 byte array containing the color table vectors for display of
                        the image.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:SIGMA" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SIGMA<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=float default=1.0</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The standard deviation or sigma of the Gaussian function used in
                        Gaussian blurring.</p>
                </dd>
                <dt id="ActiveContour::INIT:k:SPATIAL_SCALE" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    SPATIAL_SCALE<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        optional type=double default=1.0D</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Set this keyword to a two-element array that specifies the pixel scale
                        in the X and Y directions ([xscale, yscale]). The scale factors are applied when the perimeter
                        and area calculations for the final contour is made. Default is [1.0D, 1.0D].</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour_ControlsCleanup"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour_ControlsCleanup<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour_ControlsCleanup<span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour_ControlsCleanup:p:controlTLB" style="text-decoration: none; color: rgb(0, 0, 255);">controlTLB</a></span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">When the Controls TLB dies, we come here to clean up. If we created the
                    image display window, then we should destroy ourselves, since all windows have now disappeared.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour_ControlsCleanup:p:controlTLB" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    controlTLB<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">in
                        required</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">The widget identifier of the top-level base that just died.</p>
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour_WidgetEvents"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour_WidgetEvents<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour_WidgetEvents<span class="argument">,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour_WidgetEvents:p:event" style="text-decoration: none; color: rgb(0, 0, 255);">event</a></span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">All widget events come through here first, where they are routed to the
                    appropriate event handler method.</p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour_WidgetEvents:p:event" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    event<span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;"></span>
                </dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                </dd>
            </dl>
        </div>
        <div class="routine-details details" id="ActiveContour__Define"
            style="border: 1px dotted silver; margin-top: 1em; padding: 1em;">
            <h2 class="routine-name"
                style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 0px; margin-bottom: 0px;">ActiveContour__Define<span
                    class="routine-attributes"
                    style="font-size: 16.8px; margin-left: 3em; color: rgb(56, 72, 6);"></span></h2>
            <p class="syntax" style="line-height: 1.4; margin-top: 1em; margin-left: 1.5em; text-indent: -1.5em;"><code
                    style="font-family: Monaco, &quot;Courier New&quot;, Courier, monospace; font-size: 15.2px;">ActiveContour__Define<span class="argument"><span> </span>[,<span> </span><a href="https://web.archive.org/web/20211130040222fw_/http://idlcoyote.com/idldoc/snake/activecontour__define.html#ActiveContour__Define:p:class" style="text-decoration: none; color: rgb(0, 0, 255);">class</a>]</span></code>
            </p>
            <div class="small " style="font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                <p style="line-height: 1.4;">This is the class definition module. Structures used to manipulate map
                    projectatum information are also created here.</p>
                <p style="line-height: 1.4;"></p>
            </div>
            <h3 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">Parameters</h3>
            <dl>
                <dt id="ActiveContour__Define:p:class" style="color: rgb(135, 30, 49); margin-left: 2em;">
                    class<span> </span><span class="smaller"
                        style="font-family: Verdana, Helvetica, sans-serif; font-size: 12.8px; color: rgb(56, 72, 6); margin-left: 2em;">out
                        optional type=structure</span></dt>
                <dd class="small"
                    style="margin: 0.5em 2em 1em 4em; font-family: Verdana, Helvetica, sans-serif; font-size: 14.4px;">
                    <p style="line-height: 1.4;">Occasionally, it is useful to have an object class definition as a
                        structure variable. Using this output keyword will allow that.</p>
                    <p style="line-height: 1.4;"></p>
                </dd>
            </dl>
        </div>
    </div>
    <div id="attributes"
        style="color: rgb(0, 0, 0); font-family: Helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
        <h2 style="font-weight: normal; color: rgb(135, 30, 49); margin-top: 1.5em;">File attributes</h2>
        Modification date: Fri Oct 25 18:08:42 2013
        Lines: 2,933
        Docformat: rst rst
    </div>
</body>

</html>