---
title: Preliminary Integrated Earth System Analysis (PIESA)
last_updated: 2011-01-12T16:40:12+00:00
---
Experiments based on PIESA tag: piesa-Fortuna-2_1_p2-m16

Restarts from:

`discover:/discover/nobackup/projects/gmao/iesa/aerosol/Data/restarts/144x91/19991231`  
`pleiades:/nobackupp10/pcolarco/restart0/piesa/b72/19991231`

Naming convention is:\[F\|R\]\[p\|c\]\_\[mm\|dm\|dd\]\[description\]

*F* = Free Running (GCM)

*R* = Replay

*p* = passive aerosols (no aerosol forcing) -- if omitted, interactive aerosol forcing is assumed

*c* = forcing by climatological aerosols -- if omitted, interactive aerosol forcing is assumed

*mm* = monthly-mean BB emissions

*dm* = daily-mean BB emission

*dd* = daily-mean BB emissions with prescribed diurnal cycle

<table>
<caption>style="border-bottom: 1px solid grey;" | <em>Table 1.</em> List of PIESA Experiments</caption>
<thead>
<tr>
<th><p>Experiment</p></th>
<th><p>Description</p></th>
<th><p>Status</p></th>
<th><p>System</p></th>
<th><p>Contact</p></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="5" style="border-bottom: 1px solid grey;"></td>
</tr>
<tr>
<td><p>dR_ddQFEDx</p></td>
<td><p>Globally scaled daily-mean QFED-v2.1 with prescribed diurnal cycle, d-resolution</p></td>
<td><p>pending</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>dR_mmNOBB</p></td>
<td><p>Biomass burning emissions set to zero, d-resolution</p></td>
<td><p>in progress</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_ddQFED_MISR</p></td>
<td><p>Globally scaled daily-mean QFED-v2.1 with prescribed diurnal cycle</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_ddQFED_MISR_MARING</p></td>
<td><p>Similar to R_ddQFED_MISR except for modified DU settling velocity</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_control</p></td>
<td><p>Interactive aerosol forcing, monthly mean GFEDv2 BB emissions</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>R_dust2</p></td>
<td><p>As in <strong>R_control</strong>, but with dust emission tuning constant increased by factor of 2</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>R_noDUST</p></td>
<td><p>As in <strong>R_control</strong>, but with dust emissions set to zero</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>F_control_p2-m16</p></td>
<td><p>Interactive aerosol forcing, monthly mean GFEDv2 BB emissions; redo with p2-m16</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>F_control_p2-m16_2</p></td>
<td><p>Same as <strong>F_control_p2-m16</strong> but restarts for 20000103_21z</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>F_control_p2-m16_3</p></td>
<td><p>Same as <strong>F_control_p2-m16</strong> but restarts for 20000106_21z</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fc_mmControl_p2-m16</p></td>
<td><p>As in <strong>F_control_p2-m16</strong> but forced by monthly-mean varying aerosol climatology</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fc_mmControl_p2-m16_2</p></td>
<td><p>As in <strong>Fc_mmControl_p2-m16</strong> but restarts for 20000103_21z</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fc_mmControl_p2-m16_3</p></td>
<td><p>As in <strong>Fc_mmControl_p2-m16</strong> but restarts for 20000106_21z</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fc_yyControl_p2-m16</p></td>
<td><p>As in <strong>F_control_p2-m16</strong> but forced by 12-month aerosol climatology from that run</p></td>
<td><p>pending</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fc_yyControl_p2-m16_2</p></td>
<td><p>As in <strong>Fc_yyControl_p2-m16</strong> but restarts for 20000103_21z</p></td>
<td><p>pending</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fc_yyControl_p2-m16_3</p></td>
<td><p>As in <strong>Fc_yyControl_p2-m16</strong> but restarts for 20000106_21z</p></td>
<td><p>pending</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>F_dustv3</p></td>
<td><p>As in <strong>F_control</strong> but with modified dust optics (v3)</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>Fp_control</p></td>
<td><p>No aerosol forcing, monthly mean GFEDv2 BB emissions</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>Fp_control_2</p></td>
<td><p>Same as <strong>Fp_control</strong> but restarts for 20000103_21z</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fp_control_3</p></td>
<td><p>Same as <strong>Fp_control</strong> but restarts for 20000106_21z</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>F_mmNOBB</p></td>
<td><p>As in <strong>F_control</strong>, but with BB emissions set to zero</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>F_noDUST</p></td>
<td><p>As in <strong>F_control</strong>, but with dust emissions set to zero</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><p><em>piesa-Fortuna-2_1_p1-m15</em></p></td>
</tr>
<tr>
<td><p>R_mmNOBB</p></td>
<td><p>Biomass burning emissions set to zero</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_ddQFED</p></td>
<td><p>Daily-mean QFED-v2.1 with prescribed diurnal cycle</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_dmQFED</p></td>
<td><p>Daily mean QFED-v2.1 emissions</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_ddQFEDtf</p></td>
<td><p>Only QFED-v2.1 BB emissions due to tropical forests</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_ddQFEDxf</p></td>
<td><p>Only QFED-v2.1 BB emissions due to extra-tropical forests</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_ddQFEDsv</p></td>
<td><p>Only QFED-v2.1 BB due to savanna</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_ddQFEDgl</p></td>
<td><p>Only QFED-v2.1 BB due to grassland</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><p><em>piesa-Fortuna-2_1_p1-m11</em></p></td>
</tr>
<tr>
<td><p>R_mmNOBB</p></td>
<td><p>Biomass burning emissions set to zero</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_mmQFED</p></td>
<td><p>Interactive aerosol forcing, monthly mean QFED-v2.1 BB emissions</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>R_dmQFED</p></td>
<td><p>Daily mean QFED-v2.1 emissions</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><p><em>piesa-Fortuna-2_1_p1-m10</em></p></td>
</tr>
<tr>
<td><p>F_control</p></td>
<td><p>Interactive aerosol forcing, monthly mean GFED-v2 BB emissions</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>Fc_mmControl</p></td>
<td><p>As in <strong>F_control</strong> but forced by monthly-mean <strong>F_control</strong> aerosol climatology</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>Fp_control</p></td>
<td><p>No aerosol forcing, monthly mean GFEDv2 BB emissions</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>F_dustv3</p></td>
<td><p>As in <strong>F_control</strong> but with modified dust optics (v3)</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>R_control</p></td>
<td><p>Interactive aerosol forcing, monthly mean GFED-v2 BB emissions</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><p><em>piesa-Fortuna-2_1_p1-m4</em></p></td>
</tr>
<tr>
<td><p>F_control</p></td>
<td><p>Interactive aerosol forcing, monthly mean GFED-v2 BB emissions</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>Fp_control</p></td>
<td><p>No aerosol forcing, monthly mean GFEDv2 BB emissions</p></td>
<td><p>in progress</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>Fc_control</p></td>
<td><p>As in <strong>F_control</strong> but forced by 2000-2006 <strong>F_control</strong> aerosol climatology</p></td>
<td><p>pending</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>F_dustv3</p></td>
<td><p>As in <strong>F_control</strong> but with modified dust optics (v3)</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Pete</p></td>
</tr>
<tr>
<td><p>Fc_dustv3</p></td>
<td><p>As in <strong>F_dustv3</strong> but forced by 2000-2006 <strong>F_dustv3</strong> aerosol climatology</p></td>
<td><p>completed</p></td>
<td><p>pleiades</p></td>
<td><p>Cynthia</p></td>
</tr>
<tr>
<td><p>F_mmQFED</p></td>
<td><p>As in <strong>R_mmQFED</strong>, but no replay</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>F_mmQFEDec</p></td>
<td><p>As in <strong>F_mmQFED</strong>, but BB emissions calculated using the ECMWF global constant</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td><p>F_mmNOBB</p></td>
<td><p>As in <strong>F_control</strong>, but with BB emissions set to zero</p></td>
<td><p>completed</p></td>
<td><p>discover</p></td>
<td><p>Anton</p></td>
</tr>
<tr>
<td colspan="5" style="border-bottom: 1px solid grey;"></td>
</tr>
</tbody>
</table>

Output from various runs are stored in the contact (owner) archive space on the respective machine indicated. Monthly mean files are being accumulated in:

`/discover/nobackup/projects/gmao/iesa/aerosol/Experiments`
