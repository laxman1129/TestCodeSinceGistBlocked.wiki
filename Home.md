/**
 * Used code from http://www.algosome.com/articles/java-jcombobox-autocomplete.html
 */
package com.x.autocomplete;

import java.awt.Component;
import java.awt.event.FocusEvent;
import java.awt.event.FocusListener;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Collections;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

import javax.swing.JComboBox;
import javax.swing.JFrame;
import javax.swing.SwingUtilities;
import javax.swing.event.DocumentEvent;
import javax.swing.event.DocumentListener;
import javax.swing.text.JTextComponent;

public class SearchField extends JComboBox {
	private static final long serialVersionUID = 2324904796818935172L;
	private List<String> dataList = new ArrayList<String>();

	public SearchField() {
		super();
		setEditable(true);
		Component c = getEditor().getEditorComponent();
		if (c instanceof JTextComponent) {
			prepareAutoComplete(c);
		}

	}

	private void prepareAutoComplete(Component c) {
		final JTextComponent tc = (JTextComponent) c;
		tc.getDocument().addDocumentListener(addDocumentListener(tc));
		tc.addFocusListener(addFocusListener(tc));
	}

	private DocumentListener addDocumentListener(final JTextComponent tc) {
		return new DocumentListener() {
			@Override
			public void changedUpdate(DocumentEvent e) {
				// NOOP
			}

			@Override
			public void insertUpdate(DocumentEvent e) {
				update(tc);
			}

			@Override
			public void removeUpdate(DocumentEvent e) {
				update(tc);
			}
		};
	}

	private FocusListener addFocusListener(final JTextComponent tc) {
		return new FocusListener() {
			@Override
			public void focusGained(FocusEvent e) {
				if (tc.getText().length() > 0) {
					setPopupVisible(true);
				}
			}

			@Override
			public void focusLost(FocusEvent e) {
				// NOOP
			}
		};
	}

	private void update(final JTextComponent tc) {
		SwingUtilities.invokeLater(new Runnable() {
			@Override
			public void run() {
				List<String> founds = new ArrayList<String>(search(tc.getText()));
				Set<String> foundSet = new HashSet<String>();
				for (String s : founds) {
					foundSet.add(s.toLowerCase());
				}
				Collections.sort(founds);
				setEditable(false);
				removeAllItems();
				if (!foundSet.contains(tc.getText().toLowerCase())) {
					addItem(tc.getText());
				}

				for (String s : founds) {
					addItem(s);
				}
				setEditable(true);
				setPopupVisible(true);
			}
		});
	}

	public Collection<String> search(String value) {
		List<String> searchedList = new ArrayList<String>();

		for (String data : dataList) {
			if (data.toLowerCase().indexOf(value.toLowerCase()) >= 0) {
				searchedList.add(data);
			}
		}

		return searchedList;
	}

	public List<String> getDataList() {
		return dataList;
	}

	public void setDataList(List<String> dataList) {
		this.dataList = dataList;
	}
	
	public static void main(String[] args) {
		JFrame frame = new JFrame();
		SearchField searchField = new SearchField();
		List<String> myWords = new ArrayList<String>();
		myWords.add("Laxman");
		myWords.add("Rohit");
		myWords.add("Rahul");
		myWords.add("Sagar");
		myWords.add("Anish");

		searchField.setDataList(myWords);
		
		frame.add(searchField);
		frame.pack();
		frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		frame.setVisible(true);
	}

}

