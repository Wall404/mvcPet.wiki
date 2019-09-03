# Borrar y Crear Tabla Precio

~~~sql
USE [Safari]
GO

ALTER TABLE [dbo].[Precio] DROP CONSTRAINT [FK_Precio_TipoServicio]
GO

/****** Object:  Table [dbo].[Precio]    Script Date: 2/9/2019 22:56:12 ******/
DROP TABLE [dbo].[Precio]
GO

/****** Object:  Table [dbo].[Precio]    Script Date: 2/9/2019 22:56:12 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Precio](
	[TipoServicioId] [int] NOT NULL,
	[FechaDesde] [date] NOT NULL,
	[FechaHasta] [date] NOT NULL,
	[Valor] [decimal](10, 2) NOT NULL,
	[Id] [int] IDENTITY(1,1) NOT NULL,
 CONSTRAINT [PK_Precio] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO

ALTER TABLE [dbo].[Precio]  WITH CHECK ADD  CONSTRAINT [FK_Precio_TipoServicio] FOREIGN KEY([TipoServicioId])
REFERENCES [dbo].[TipoServicio] ([Id])
GO

ALTER TABLE [dbo].[Precio] CHECK CONSTRAINT [FK_Precio_TipoServicio]
GO
~~~