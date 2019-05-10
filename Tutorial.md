# Jet
This is a very simple example that shows the model stability in transitional flows.

## Make a bathymetry
Below is a Julia script to make the bathymetry.

    using GMT
    
    ny=16*16;
    nx=16*32;
    
    dx=5.0;
    
    xmin=0;
    xmax=nx*dx;

    ymin=0;
    ymax=ny*dx;
    
    Bathy=zeros(nx,ny);

    Bathy.=-5.0;

    Bathy[170:172,:].=5.0;
    Bathy[170:172,127:129].=-5.0;

    Bathy[:,1:2].=5.0;
    Bathy[:,(end-1):end].=5.0;

    G = mat2grid(transpose(Bathy), 1,[xmin xmax ymin ymax -5.0 5.0 1 dx dx])
    cmap = grd2cpt(G);      # Compute a colormap with the grid's data range
    grdimage(G, lw=:thinnest, color=cmap, fmt=:png, show=true)

    gmtwrite("bathy.asc", G; id="ef");

The result is a grid domain looking like this:

You can download the file here

# Gaussian Wave

# Transpacific tsunami

# River + Rain

