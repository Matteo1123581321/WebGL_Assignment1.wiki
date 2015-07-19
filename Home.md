<!DOCTYPE html>
<html>
<head>

    <title>Assignment 1</title>

    <script id="vertex-shader" type="x-shader/x-vertex">
    attribute vec4 vPosition;
    void main() {
        gl_Position = vPosition;
    }
    </script>

    <script id="fragment-shader" type="x-shader/x-fragment">
    precision mediump float;
    void main() {
        gl_FragColor = vec4(0.3, 0.7, 0.1, 1.0);
    }
    </script>

    <script type="text/javascript" src="/home/matteo2311/WebGL/angelCommon/webgl-utils.js"></script>
    <script type="text/javascript" src="/home/matteo2311/WebGL/angelCommon/initShaders.js"></script>
    <script type="text/javascript" src="/home/matteo2311/WebGL/angelCommon/MV.js"></script>

    </head>

<body>

    <canvas id="gl-canvas" width="512" height="512"></canvas>

    <form>
        <label>Angle <input type="range" id="angle" min="-180" max="180" value="30"></label><br>
        <label>Steps <input type="range" id="steps" min="1" max="7" value="5"></label>
    </form>

    <script type="text/javascript">
        "use strict";
        var canvas;
        var gl;
        var program;
        var controlAngle = document.getElementById('angle');
        var controlSteps = document.getElementById('steps');
        var angle = -30;
        var steps = 5;
        var points;
        // onchange for IE
        controlAngle.oninput = controlAngle.onchange = function() {
            angle = -controlAngle.value;
            update();
        };
        controlSteps.oninput = controlSteps.onchange = function() {
            steps = controlSteps.value;
            update();
        };
        function toRad (deg) { return deg  * Math.PI / 180 };
        window.onload = function () {
            canvas = document.getElementById("gl-canvas");
            gl = WebGLUtils.setupWebGL(canvas);
            if (!gl) { alert("WebGL isn't available"); }
            //  Load shaders and initialize attribute buffers
            program = initShaders(gl, "vertex-shader", "fragment-shader");
            gl.useProgram(program);
            //  Configure WebGL
            gl.viewport(0, 0, canvas.width, canvas.height);
            gl.clearColor(1.0, 1.0, 1.0, 1.0);
            // Load the data into the GPU
            var bufferId = gl.createBuffer();
            gl.bindBuffer(gl.ARRAY_BUFFER, bufferId);
            // Associate out shader variables with our data buffer
            var vPosition = gl.getAttribLocation(program, "vPosition");
            gl.vertexAttribPointer(vPosition, 2, gl.FLOAT, false, 0, 0);
            gl.enableVertexAttribArray(vPosition);
            update();
        };
        function rotate(p) {
            var res = [];
            var d = Math.sqrt(p[0] * p[0] + p[1] * p[1]);
            res[0] = p[0] * Math.cos(toRad(d * angle)) - p[1] * Math.sin(toRad(d * angle));
            res[1] = p[0] * Math.sin(toRad(d * angle)) + p[1] * Math.cos(toRad(d * angle));
            // res[0] = p[0] * Math.cos(toRad(angle)) - p[1] * Math.sin(toRad(angle));
            // res[1] = p[0] * Math.sin(toRad(angle)) + p[1] * Math.cos(toRad(angle));
            return res;
        }
        function triangle(a, b, c) {
            points.push(rotate(a), rotate(b), rotate(c));
        }
        function divideTriangle(a, b, c, count) {
            // check for end of recursion
            if (count === 0) {
                triangle(a, b, c);
            } else {
                //bisect the sides
                var ab = mix(a, b, 0.5);
                var ac = mix(a, c, 0.5);
                var bc = mix(b, c, 0.5);
                --count;
                // three new triangles
                divideTriangle(a, ab, ac, count);
                divideTriangle(c, ac, bc, count);
                divideTriangle(b, bc, ab, count);
            }
        }
        function update() {
            // First, initialize the corners of our gasket with three points.
            // Centered triangle
            var vertices = [
                vec2( Math.cos(toRad(30)), -0.5),
                vec2(-Math.cos(toRad(30)), -0.5),
                vec2(0, 1)
            ];
            // Empty points array
            points = [];
            divideTriangle(vertices[0], vertices[1], vertices[2], steps);
            gl.bufferData(gl.ARRAY_BUFFER, flatten(points), gl.STATIC_DRAW);
            render();
        }
        function render() {
            gl.clear(gl.COLOR_BUFFER_BIT);
            gl.drawArrays(gl.TRIANGLES, 0, points.length);
        }
    </script>


</body>
</html>


